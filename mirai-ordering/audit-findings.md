# Mirai Ordering System — Security Assessment (Working Notes)

**Target:** mirai-ordering-system (Next.js App Router + Auth.js + Supabase)
**Methodology:** White-box (source code review) + dynamic testing (Burp Suite Community)
**Environment:** local (http://localhost:3000)
**Tester:** pridelique
**Date:** 2026-11-25 to 2026-11-26
**Summary:** 9 findings (1 High, 5 Medium, 3 Low) — 7 fixed and verified, 1 partially fixed, 1 assessed.

---

## Findings at a glance

| # | Severity | Finding | Area | Status |
|---|----------|---------|------|--------|
| 1 | High | Price tampering | POST /api/cart | Fixed & verified |
| 2 | Medium | Client-only password policy | register & user/update | Fixed & verified |
| 3 | Medium | Unused endpoint, no access control | /api/checkout | Fixed & verified (deleted) |
| 4 | Low | Missing input validation | GET /api/chat?after | Fixed & verified |
| 5 | Medium | File upload Content-Type bypass | POST /api/payment | Fixed & verified |
| 6 | Medium | No login rate limiting | auth.tsx | Fixed & verified |
| 7 | Low | Missing security headers | next.config.ts | Fixed & verified |
| 8 | Medium | Vulnerable dependencies | npm audit | Partially fixed (18/21) |
| 9 | Low | Hardcoded Supabase anon key | app/lib/supabase.tsx | Assessed (not exploitable), remediated |

---

## How I approached this

1. Enumerated the attack surface from source: every `route.tsx` under `app/api/`
   maps 1:1 to an API path, and each file's `searchParams.get()` / `request.json()`
   reveals the parameters it accepts.
2. Read each route for the two checks that matter: authentication (`auth()`) and
   authorization (ownership / role).
3. Confirmed every suspected issue dynamically in Burp, then checked the actual
   impact at the destination (DB row / charged amount), not just the HTTP status.
4. Created two test users (A, B) so cross-user access could be tested.

---

## Part 1 — Findings

### [HIGH] Price tampering — POST /api/cart

**How I found it**
- Reading `CartContext.tsx` (client), the add-to-cart call sends the price from
  the browser:
  `body: JSON.stringify({ name, price: item.price, image, qty })`
- Cross-checking `app/api/cart/route.tsx`, the server stores that value directly:
  `.insert([{ ..., price: Number(price) || 0, ... }])`
  — no comparison against a trusted source.
- A trusted price source exists (`app/api/prices/route.tsx` pulls prices from a
  Google Sheet) but the cart route never calls it.

**Proof of concept**
1. Logged in, added an item, captured `POST /api/cart` in Burp, sent to Repeater.
2. Changed `"price"` to `1`, forwarded the request.
3. Reloaded the cart and started checkout — the amount due showed **1 THB**.

![POST /api/cart with price set to 1 in Burp Repeater](images/price-tampering-burp.png)
![Checkout showing 1 THB](images/price-tampering-result.png)

**Impact:** any authenticated user can buy any product for an arbitrary price →
direct financial loss.

**Fix:** ignore the client-supplied price; look the real price up server-side by
item name before inserting.

**Fix applied:** cart POST no longer accepts price from the client; it looks the
price up server-side from the Google Sheet (via `app/lib/prices.ts`) by item name.

**Verification:** re-sent `"price":1` in Burp → cart stored the real price, not 1.

![After fix: price:1 now stores the real price](images/price-tampering-after.png)

**Status:** fixed and verified.

---

### [MEDIUM] Client-only password policy — register & user/update

**How I found it**
- The register form (client) rejects passwords under 6 characters, so I checked
  whether the server repeats that check.
- In `app/api/auth/register/route.tsx` the only validation is
  `if (!name || !email || !phone || !password || !address)` — presence only, no
  length. Same pattern in `app/api/user/update/route.tsx`.
- That means the 6-character rule lives only in the browser and can be bypassed by
  calling the API directly.

**Proof of concept**
1. Submitted a valid registration, captured `POST /api/auth/register` in Burp,
   sent to Repeater.
2. Changed `"password"` to `"1"`, forwarded.
3. Response: **201 "Registration done"** — a 1-character password was accepted.

![Register API accepting a 1-character password (201)](images/weak-password-201.png)

**Impact:** client-side validation bypassed → weak passwords → easier account
takeover.

**Fix:** validate `password.length >= 6` server-side in both routes before hashing.

**Fix applied:** added `password.length >= 6` check server-side in both register
and user/update routes before hashing.

**Verification:** re-sent `"password":"1"` → 400 "Password must be at least 6 characters".
Profile update with a short password is also rejected — the password does not change.

![After fix: 1-char password rejected with 400](images/weak-password-fixed-400.png)

**Status:** fixed and verified.

---

### [MEDIUM] Unused endpoint with no access control — /api/checkout

**How I found it**
- While listing routes I noticed `app/api/checkout/route.tsx` has **no `auth()`
  call** and reads the user from the query string:
  `const email = searchParams.get("email")`.
- It then fetches a Google Apps Script URL — but the rest of the app uses Supabase.
  This route is leftover from an older backend.

**Proof of concept**
1. Logged out, requested `GET /api/checkout?email=<another user>`.
2. The endpoint responded (not 401/403) with `{"error":"Failed to fetch cart"}` —
   the upstream Apps Script is dead, so no live data leaked, but the request was
   accepted without any authentication.

**Impact:** no live leak today, but the endpoint has no access control and takes
the target identity from the client. If the upstream is ever restored or repointed
to Supabase, it leaks other users' data immediately.

**Fix:** delete the unused route (dead code).

**Fix applied:** deleted the unused `app/api/checkout/route.tsx`.

**Verification:** GET /api/checkout → 404.

**Status:** fixed and verified.

---

### [LOW] Missing input validation — GET /api/chat?after

**How I found it**
- `app/api/chat/route.tsx` reads `const after = Number(searchParams.get("after"))`
  and uses it in a query without checking it's a valid number.
- Fuzzing the parameter with a non-numeric value was the obvious test.

**Proof of concept**
- `GET /api/chat?after=abc` → **500 "Failed to load messages"**
  (`Number("abc")` → NaN → query fails).

![/api/chat?after=abc returning 500](images/chat-after-500.png)

**Impact:** low — causes a server error; no data exposure observed.

**Fix:** validate `after` is a non-negative integer, return 400 otherwise.

**Fix applied:** validate `after` is a non-negative integer; return 400 otherwise.

**Verification:** `?after=abc` → 400 "Invalid parameter"; `?after=0` still works.

![After fix: after=abc returns 400](images/chat-validation-fixed-400.png)

**Status:** fixed and verified.

---

## Part 2 — Findings

### [MEDIUM] File upload Content-Type bypass — POST /api/payment

**How I found it**
- `app/api/payment/route.tsx` accepts the payment slip as a multipart file but
  validates it only by the client-supplied header:
  `if (!slip.type.startsWith("image/") || slip.size > MAX_SLIP_SIZE)`.
- `slip.type` is the `Content-Type` the client sets for that part, so it can be
  forged — the server never inspects the real file contents.

**Proof of concept**
1. Started checkout, captured `POST /api/payment` in Burp, sent to Repeater.
2. Replaced the slip with a plain text body but kept the forged header:
   ```
   Content-Disposition: form-data; name="slip"; filename="test.txt"
   Content-Type: image/jpeg

   this is not an image
   ```
3. Response: **200 {"ok":true}** — a non-image file was accepted and stored.

**Impact:** medium — arbitrary non-image files can be written to the slips bucket;
with a permissive viewer this could enable stored-content attacks.

**Fix:** validate the real file type by its magic bytes, not the client header.

**Fix applied:** added `detectImageType()` in the payment route that reads the
file's leading bytes and accepts only real JPEG/PNG/GIF/WebP. The stored filename
and Content-Type are derived from the detected type, not from client input.

**Verification:**
- The same forged text-as-image upload now returns **400 "Slip must be a valid image"**.
- Regression: a genuine JPEG is still accepted — the check validates the file's
  content, not its name, so a real image (even named `test.txt`) uploads normally.

![After fix: forged text-as-image rejected with 400](images/slip-upload-fixed-400.png)
![Fix validates content, not filename: a real JPEG named test.txt is accepted (200)](images/slip-realimage-200.png)

**Residual risk:** magic-byte validation stops renamed files but not polyglots
(a valid image header prepended to a payload). For full protection, re-encode the
image server-side after upload.

**Status:** fixed and verified.

---

### [MEDIUM] No rate limiting on login — auth.tsx

**How I found it**
- The Auth.js `authorize()` callback in `auth.tsx` looks the user up and compares
  the password with bcrypt, but there is no attempt counter or lockout — login can
  be retried without limit.

**Proof of concept**
- Submitting wrong passwords for a known email repeatedly produced a normal failure
  every time, with no throttling — brute force is unrestricted.

**Impact:** medium — unlimited guesses enable password brute-forcing / credential
stuffing against known accounts.

**Fix:** throttle failed logins per account.

**Fix applied:** added an in-memory limiter in `auth.tsx` — 5 failed attempts per
email within a 15-minute window. A failure increments the counter; a success resets
it; while locked, `authorize()` returns before the password check.

**Verification:** after 5 failures the server logs `Password mismatch.`; the 6th and
later attempts log `Too many attempts, temporarily locked.` and are rejected.
Supplying the correct password while locked still fails → the block is enforced
server-side.

![Login: password mismatch then locked after repeated failures](images/rate-limit-after.png)

**Residual risk:** the counter is in-memory, so it resets on restart and is not
shared across instances — back it with Redis/Upstash for production. The login UI
returns the same generic error whether the password is wrong or the account is
locked; a distinct message is an optional UX improvement.

**Status:** fixed and verified.

---

### [LOW] Missing security headers

**How I found it**
- Inspecting any response in Burp, the app returned `X-Powered-By: Next.js` and none
  of the common hardening headers (`X-Frame-Options`, `X-Content-Type-Options`,
  `Referrer-Policy`).

**Proof of concept**
- The `GET /en` response included `X-Powered-By: Next.js` and no frame / MIME /
  referrer headers.

**Impact:** low — framework fingerprinting, plus missing clickjacking and
MIME-sniffing protections.

**Fix:** remove the fingerprint header and add standard security headers.

**Fix applied:** in `next.config.ts`, set `poweredByHeader: false` and added a
`headers()` rule for all paths: `X-Frame-Options: DENY`,
`X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`.

**Verification:** responses now carry the three headers and no longer expose
`X-Powered-By` (confirmed on the `GET /en` response).

**Status:** fixed and verified.

---

### [MEDIUM] Vulnerable dependencies

**How I found it**
- `npm audit` reported 21 vulnerabilities in the dependency tree.

**Impact:** medium — known vulnerabilities in third-party packages.

**Fix:** apply available non-breaking updates; review the rest.

**Fix applied:** ran `npm audit fix` → 18 resolved. The remaining 3 (`next`,
`postcss`, `sharp`) require a Next.js v16 major upgrade and were deferred to avoid
breaking changes (tracked as accepted risk).

**Verification:** `npm audit` afterward reports 3 remaining (all requiring the
Next.js v16 major upgrade); the application runs normally after the fix.

**Status:** partially fixed (18/21); 3 deferred as accepted risk.

---

### [LOW] Hardcoded Supabase anon key — app/lib/supabase.tsx

**How I found it**
- Ran `gitleaks detect` across the full git history (86 commits).
- It flagged one high-entropy JWT: the Supabase `anonKey` hardcoded in
  `app/lib/supabase.tsx`.

**Assessment (why this is low, not critical)**
- The flagged value is the Supabase **anon (public) key**, which is shipped to the
  browser by design. With Row Level Security enabled (see Verified secure), it
  cannot read or write other users' rows, so the exposure is not exploitable.
- The **service role key** (full database access, bypasses RLS) was **not** present
  anywhere in history — it lives only in the gitignored `.env`, as it should.
- gitleaks flags any high-entropy JWT; telling the anon key apart from the service
  key is the judgment that matters here.

**Impact:** low — a public-by-design key is exposed; no sensitive key leaked.

**Fix:** move the anon key to an environment variable, so configuration is kept out
of source and no real secret is ever hardcoded next to it.

**Fix applied:** moved the key to `NEXT_PUBLIC_SUPABASE_ANON_KEY` in `.env.local`
(gitignored); `supabase.tsx` now reads from `process.env`. No history rewrite was
performed — unnecessary for a public key.

**Verification:** `gitleaks detect` still reports the key at the original commit
(git history is immutable), which is expected and acceptable for a public key; the
current source no longer hardcodes it.

![gitleaks detect: one finding, the public anon key in git history](images/gitleaks-result.png)

**Status:** assessed (not exploitable); remediated for hygiene.

---

## Verified secure (tested, no issue)

### /api/user/update — no IDOR
- Code uses the session email, not the request body:
  `const userEmail = session.user.email` → `.eq("email", userEmail)`.
- PoC: as user A, sent the update with `"email"` set to **B's** email and
  `"name":"HACKED"`. Result: **A's own** name changed, B untouched → the body
  email is ignored.

### /api/cart, /api/chat, /api/orders — no IDOR
- All three filter by `.eq("user_email", email)` where email comes from the session.
- None accepts a user id/email from the client, so there is no parameter to tamper.
- PoC: logged in as B, `GET /api/orders` returned only B's orders.
- Note on `after`: it is a pagination cursor (`.gt("id", after)`), scoped to the
  session user — it selects *which* of your own messages to return, not whose.

### /api/admin/* — vertical access control
- Both admin routes call `isAdmin()` which checks `session.user.role === "admin"`;
  role comes from the encrypted Auth.js JWT, which the client cannot forge.
- PoC: as a normal user, `GET /api/admin/orders` → **403 "Forbidden"**.

### Supabase Row Level Security — enabled
- RLS is enabled on all tables (`users`, `cart`, `chat_messages`). The public anon
  key is exposed client-side by design, but with RLS on it cannot read or write
  other users' rows. (verified in the Supabase dashboard)

### Negative quantity — blocked
- `POST /api/cart` validates `!Number.isInteger(quantity) || quantity <= 0`.
- PoC: sent `"qty":-5` → rejected (not added to cart).

### Password storage
- `auth.tsx` / register / update hash with bcrypt + salt (`bcrypt.hash`), compare
  with `bcrypt.compare`. No plaintext storage. (code review)

### Reflected/stored XSS via React
- `grep` for `dangerouslySetInnerHTML` across components → no matches. React escapes
  output by default, so the common XSS sink is absent. (code review)

---

## Scope & recommended follow-up

This assessment used manual white-box source review plus dynamic testing with Burp
Suite, covering authentication, authorization, input validation, business logic,
file upload, security headers, dependency hygiene, and secret scanning (gitleaks).

As a natural next step, further automated tooling would complement the manual work:
static analysis (Semgrep) and automated DAST (OWASP ZAP). These are recommended for
a follow-up round.
