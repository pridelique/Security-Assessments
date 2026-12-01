# Mirai Ordering System — Security Assessment (Working Notes)

**Target:** mirai-ordering-system (Next.js App Router + Auth.js + Supabase)
**Method:** White-box (source code review) + dynamic testing (Burp Suite Community)
**Environment:** local (http://localhost:3000)
**Tester:** pridelique
**Date:** 2026-11-25 to 2026-11-26
**Summary:** 9 findings (1 High, 5 Medium, 3 Low) — 7 fixed and verified, 1 partly fixed, 1 assessed.

---

## Findings at a glance

| #   | Severity | Finding                           | Area                   | Status                                 |
| --- | -------- | --------------------------------- | ---------------------- | -------------------------------------- |
| 1   | High     | Price tampering                   | POST /api/cart         | Fixed & verified                       |
| 2   | Medium   | Password rule only in the browser | register & user/update | Fixed & verified                       |
| 3   | Medium   | Unused endpoint, no access check  | /api/checkout          | Fixed & verified (deleted)             |
| 4   | Low      | Missing input check               | GET /api/chat?after    | Fixed & verified                       |
| 5   | Medium   | File upload Content-Type bypass   | POST /api/payment      | Fixed & verified                       |
| 6   | Medium   | No login rate limiting            | auth.tsx               | Fixed & verified                       |
| 7   | Low      | Missing security headers          | next.config.ts         | Fixed & verified                       |
| 8   | Medium   | Vulnerable dependencies           | npm audit              | Partly fixed (18/21)                   |
| 9   | Low      | Hardcoded Supabase anon key       | app/lib/supabase.tsx   | Assessed (not exploitable), remediated |

---

## How I approached this

1. I listed the attack surface from the code: every `route.tsx` under `app/api/`
   is one API path, and each file's `searchParams.get()` / `request.json()` shows
   the inputs it takes.
2. I read each route for the two checks that matter: authentication (`auth()`) and
   authorization (ownership / role).
3. I confirmed each suspected issue in Burp, then checked the real effect at the
   end (the database row / the price charged), not just the HTTP status.
4. I made two test users (A, B) so I could test access between users.

---

## Part 1 — Findings

### [HIGH] Price tampering — POST /api/cart

**How I found it**

- In `CartContext.tsx` (client), the add-to-cart call sends the price from the
  browser: `body: JSON.stringify({ name, price: item.price, image, qty })`
- In `app/api/cart/route.tsx`, the server stores that value directly:
  `.insert([{ ..., price: Number(price) || 0, ... }])` — it does not compare it to
  a trusted source.
- A trusted price source exists (`app/api/prices/route.tsx` pulls prices from a
  Google Sheet), but the cart route never calls it.

**Proof of concept**

1. Logged in, added an item, caught `POST /api/cart` in Burp, sent it to Repeater.
2. Changed `"price"` to `1` and sent the request.
3. Reloaded the cart and started checkout — the amount due showed **1 THB**.

![POST /api/cart with price set to 1 in Burp Repeater](images/price-tampering-burp.png)
![Checkout showing 1 THB](images/price-tampering-result.png)

**Impact:** any logged-in user can buy any product for any price -> direct money
loss.

**Fix:** ignore the price from the client; look the real price up on the server by
item name before saving.

**Fix applied:** the cart POST no longer takes the price from the client. It looks
the price up on the server from the Google Sheet (via `app/lib/prices.ts`) by item
name.

**Verification:** I sent `"price":1` again in Burp -> the cart stored the real
price, not 1.

![After fix: price:1 now stores the real price](images/price-tampering-after.png)

**Status:** fixed and verified.

---

### [MEDIUM] Password rule only in the browser — register & user/update

**How I found it**

- The register form (client) blocks passwords under 6 characters, so I checked if
  the server checks the same thing.
- In `app/api/auth/register/route.tsx` the only check is
  `if (!name || !email || !phone || !password || !address)` — it only checks the
  field is there, not its length. The same pattern is in
  `app/api/user/update/route.tsx`.
- So the 6-character rule only lives in the browser, and you can skip it by calling
  the API directly.

**Proof of concept**

1. Sent a normal registration, caught `POST /api/auth/register` in Burp, sent it to
   Repeater.
2. Changed `"password"` to `"1"` and sent it.
3. Response: **201 "Registration done"** — a 1-character password was accepted.

![Register API accepting a 1-character password (201)](images/weak-password-201.png)

**Impact:** the browser check is skipped -> weak passwords -> easier account
takeover.

**Fix:** check `password.length >= 6` on the server in both routes before hashing.

**Fix applied:** added the `password.length >= 6` check on the server in both the
register and user/update routes before hashing.

**Verification:** I sent `"password":"1"` again -> 400 "Password must be at least 6
characters". Changing the profile password to a short one is also refused — the
password does not change.

![After fix: 1-char password rejected with 400](images/weak-password-fixed-400.png)

**Status:** fixed and verified.

---

### [MEDIUM] Unused endpoint with no access check — /api/checkout

**How I found it**

- While listing the routes, I saw that `app/api/checkout/route.tsx` has **no
  `auth()` call** and reads the user from the query string:
  `const email = searchParams.get("email")`.
- It then calls a Google Apps Script URL — but the rest of the app uses Supabase.
  This route is left over from an older backend.

**Proof of concept**

1. Logged out, sent `GET /api/checkout?email=<another user>`.
2. The endpoint answered (not 401/403) with `{"error":"Failed to fetch cart"}` —
   the old Apps Script is dead, so no live data leaked, but the request was
   accepted with no login at all.

**Impact:** no live leak today, but the endpoint has no access check and takes the
target user from the client. If the old backend is ever turned on again or pointed
at Supabase, it leaks other users' data at once.

**Fix:** delete the unused route (dead code).

**Fix applied:** deleted the unused `app/api/checkout/route.tsx`.

**Verification:** GET /api/checkout -> 404.

**Status:** fixed and verified.

---

### [LOW] Missing input check — GET /api/chat?after

**How I found it**

- `app/api/chat/route.tsx` reads `const after = Number(searchParams.get("after"))`
  and uses it in a query without checking it is a real number.
- The obvious test was to fuzz the parameter with a non-number value.

**Proof of concept**

- `GET /api/chat?after=abc` -> **500 "Failed to load messages"**
  (`Number("abc")` -> NaN -> the query fails).

![/api/chat?after=abc returning 500](images/chat-after-500.png)

**Impact:** low — it causes a server error; I saw no data exposure.

**Fix:** check that `after` is a non-negative whole number, else return 400.

**Fix applied:** check that `after` is a non-negative whole number; return 400 if
not.

**Verification:** `?after=abc` -> 400 "Invalid parameter"; `?after=0` still works.

![After fix: after=abc returns 400](images/chat-validation-fixed-400.png)

**Status:** fixed and verified.

---

## Part 2 — Findings

### [MEDIUM] File upload Content-Type bypass — POST /api/payment

**How I found it**

- `app/api/payment/route.tsx` takes the payment slip as a file but only checks the
  client-supplied header:
  `if (!slip.type.startsWith("image/") || slip.size > MAX_SLIP_SIZE)`.
- `slip.type` is the `Content-Type` the client sets for that part, so it can be
  faked — the server never looks at the real file contents.

**Proof of concept**

1. Started checkout, caught `POST /api/payment` in Burp, sent it to Repeater.
2. Replaced the slip with plain text but kept the fake header:

   ```
   Content-Disposition: form-data; name="slip"; filename="test.txt"
   Content-Type: image/jpeg

   this is not an image
   ```

3. Response: **200 {"ok":true}** — a non-image file was accepted and stored.

**Impact:** medium — any non-image file can be written to the slips bucket; with a
weak viewer this could lead to stored-content attacks.

**Fix:** check the real file type by its magic bytes, not the client header.

**Fix applied:** added `detectImageType()` in the payment route. It reads the
file's first bytes and accepts only real JPEG/PNG/GIF/WebP. The stored file name
and Content-Type come from the detected type, not from the client.

**Verification:**

- The same fake text-as-image upload now returns **400 "Slip must be a valid
  image"**.
- Regression: a real JPEG is still accepted — the check reads the file's content,
  not its name, so a real image (even named `test.txt`) uploads fine.

![After fix: forged text-as-image rejected with 400](images/slip-upload-fixed-400.png)
![Fix reads content, not filename: a real JPEG named test.txt is accepted (200)](images/slip-realimage-200.png)

**Residual risk:** the magic-byte check stops renamed files but not polyglots (a
real image header put in front of a payload). For full safety, re-make the image on
the server after upload.

**Status:** fixed and verified.

---

### [MEDIUM] No rate limiting on login — auth.tsx

**How I found it**

- The Auth.js `authorize()` callback in `auth.tsx` looks the user up and compares
  the password with bcrypt, but there is no attempt counter or lockout — login can
  be tried without limit.

**Proof of concept**

- Sending wrong passwords for a known email again and again failed normally every
  time, with no throttling — brute force is not stopped.

**Impact:** medium — unlimited guesses allow password brute-forcing / credential
stuffing against known accounts.

**Fix:** limit failed logins per account.

**Fix applied:** added an in-memory limiter in `auth.tsx` — 5 failed tries per
email in a 15-minute window. A fail adds to the counter; a success resets it; while
locked, `authorize()` returns before the password check.

**Verification:** after 5 fails the server logs `Password mismatch.`; the 6th and
later tries log `Too many attempts, temporarily locked.` and are refused. Giving
the right password while locked still fails -> the block is done on the server.

![Login: password mismatch then locked after repeated failures](images/rate-limit-after.png)

**Residual risk:** the counter is in-memory, so it resets on restart and is not
shared across instances — use a shared store (Redis/Upstash) for production. The
login UI shows the same error whether the password is wrong or the account is
locked; a clearer message is an optional improvement.

**Status:** fixed and verified.

---

### [LOW] Missing security headers

**How I found it**

- Looking at any response in Burp, the app returned `X-Powered-By: Next.js` and
  none of the common hardening headers (`X-Frame-Options`,
  `X-Content-Type-Options`, `Referrer-Policy`).

**Proof of concept**

- The `GET /en` response had `X-Powered-By: Next.js` and no frame / MIME / referrer
  headers.

**Impact:** low — it tells the attacker the framework, and it is missing
clickjacking and MIME-sniffing protection.

**Fix:** remove the fingerprint header and add standard security headers.

**Fix applied:** in `next.config.ts`, set `poweredByHeader: false` and added a
`headers()` rule for all paths: `X-Frame-Options: DENY`,
`X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`.

**Verification:** responses now have the three headers and no longer show
`X-Powered-By` (checked on the `GET /en` response).

**Status:** fixed and verified.

---

### [MEDIUM] Vulnerable dependencies

**How I found it**

- `npm audit` reported 21 known problems in the dependency tree.

**Impact:** medium — known problems in third-party packages.

**Fix:** apply the safe updates; review the rest.

**Fix applied:** ran `npm audit fix` -> 18 fixed. The last 3 (`next`, `postcss`,
`sharp`) need a Next.js v16 major upgrade and were left for now to avoid breaking
changes (noted as accepted risk).

**Verification:** `npm audit` after the fix reports 3 left (all need the Next.js
v16 upgrade); the app still runs normally.

**Status:** partly fixed (18/21); 3 left as accepted risk.

---

### [LOW] Hardcoded Supabase anon key — app/lib/supabase.tsx

**How I found it**

- Ran `gitleaks detect` over the full git history (86 commits).
- It flagged one high-entropy JWT: the Supabase `anonKey` hardcoded in
  `app/lib/supabase.tsx`.

**Assessment (why this is low, not critical)**

- The flagged value is the Supabase **anon (public) key**, which is sent to the
  browser on purpose. With Row Level Security on (see Verified secure), it cannot
  read or write other users' rows, so it is not exploitable.
- The **service role key** (full database access, skips RLS) was **not** anywhere
  in the history — it lives only in the gitignored `.env`, as it should.
- gitleaks flags any high-entropy JWT; the key judgment is telling the anon key
  apart from the service key.

**Impact:** low — a public-by-design key is exposed; no secret key leaked.

**Fix:** move the anon key to an environment variable, so config stays out of the
code and no real secret is ever hardcoded next to it.

**Fix applied:** moved the key to `NEXT_PUBLIC_SUPABASE_ANON_KEY` in `.env.local`
(gitignored); `supabase.tsx` now reads it from `process.env`. I did not rewrite the
history — not needed for a public key.

**Verification:** `gitleaks detect` still reports the key at the old commit (git
history cannot be changed), which is expected and fine for a public key; the
current code no longer hardcodes it.

![gitleaks detect: one finding, the public anon key in git history](images/gitleaks-result.png)

**Status:** assessed (not exploitable); fixed for good practice.

---

## Verified secure (tested, no issue)

### /api/user/update — no IDOR

- The code uses the session email, not the request body:
  `const userEmail = session.user.email` -> `.eq("email", userEmail)`.
- PoC: as user A, I sent the update with `"email"` set to **B's** email and
  `"name":"HACKED"`. Result: **A's own** name changed, B untouched -> the body
  email is ignored.

### /api/cart, /api/chat, /api/orders — no IDOR

- All three filter by `.eq("user_email", email)`, where email comes from the
  session.
- None takes a user id/email from the client, so there is no value to change.
- PoC: logged in as B, `GET /api/orders` returned only B's orders.
- Note on `after`: it is a page cursor (`.gt("id", after)`), scoped to the session
  user — it chooses _which_ of your own messages to return, not whose.

### /api/admin/\* — role access check

- Both admin routes call `isAdmin()`, which checks `session.user.role === "admin"`;
  the role comes from the encrypted Auth.js JWT, which the client cannot fake.
- PoC: as a normal user, `GET /api/admin/orders` -> **403 "Forbidden"**.

### Supabase Row Level Security — on

- RLS is on for all tables (`users`, `cart`, `chat_messages`). The public anon key
  is sent to the browser on purpose, but with RLS on it cannot read or write other
  users' rows. (checked in the Supabase dashboard)

### Negative quantity — blocked

- `POST /api/cart` checks `!Number.isInteger(quantity) || quantity <= 0`.
- PoC: sent `"qty":-5` -> refused (not added to the cart).

### Password storage

- `auth.tsx` / register / update hash with bcrypt + salt (`bcrypt.hash`) and
  compare with `bcrypt.compare`. No plain-text storage. (code review)

### Reflected/stored XSS via React

- `grep` for `dangerouslySetInnerHTML` across the components -> no matches. React
  escapes output by default, so the common XSS way in is not there. (code review)

---

## Scope & recommended follow-up

This assessment used manual white-box source review plus dynamic testing with Burp
Suite, covering authentication, authorization, input validation, business logic,
file upload, security headers, dependency hygiene, and secret scanning (gitleaks).

As a next step, more automated tooling would add to the manual work: static
analysis (Semgrep) and automated DAST (OWASP ZAP). These are recommended for a
later round.
