# Mirai Ordering System — Security Assessment (Working Notes)

**Target:** mirai-ordering-system (Next.js App Router + Auth.js + Supabase)
**Methodology:** White-box (source code review) + dynamic testing (Burp Suite Community)
**Environment:** local (http://localhost:3000)
**Tester:** pridelique
**Date:** 2026-11-25
**Summary:** 4 findings (1 High, 2 Medium, 1 Low) — all fixed and verified.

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

## Findings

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

## Still to check (Part 2)
- [ ] Slip upload (/api/payment) — only checks Content-Type header; try non-image
- [ ] Supabase Row Level Security — verify enabled on all tables
- [ ] Login rate limiting — none seen in auth.tsx
- [ ] Security headers (CSP, HSTS, X-Frame-Options)
- [ ] gitleaks, npm audit, Semgrep, OWASP ZAP