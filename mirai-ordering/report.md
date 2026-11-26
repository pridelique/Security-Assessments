# Security Assessment Report — Mirai Ordering System

**Prepared by:** pridelique
**Date:** 26 November 2026
**Assessment type:** White-box source-code review + dynamic testing
**Environment:** Local development build (not production)
**Application:** Mirai Ordering System — Next.js (App Router), Auth.js, Supabase

---

## 1. Executive Summary

The Mirai Ordering System is a web application for ordering textile products (under the brand, Mirai), built on Next.js (App Router) with Auth.js for authentication and Supabase for data storage and file hosting. This assessment combined manual source-code review with dynamic testing in Burp Suite to evaluate the application's API surface, authentication and authorization, business logic, file handling, configuration, and dependencies.

Nine issues were identified: **one High, five Medium, and three Low**. The most significant was a business-logic flaw that let any authenticated user set an arbitrary product price at checkout, allowing an order to be placed for as little as 1 THB. All nine issues have been remediated: seven are **fixed and verified**, one (vulnerable dependencies) is **partially fixed** with the remainder accepted as low risk pending a major framework upgrade, and one (a public API key in source history) was **assessed as non-exploitable** and remediated for hygiene.

The application's core access-control model proved sound. Supabase Row Level Security is enabled on all tables, administrative routes enforce a role check backed by a tamper-proof session token, and user-scoped queries derive identity from the session rather than from client input. No SQL injection or cross-site scripting vulnerabilities were found.

**Risk posture:** the single High-severity flaw carried direct financial impact and has been closed. Residual risk is low and limited to a planned dependency upgrade and optional hardening (shared-store rate limiting for multi-instance deployments).

---

## 2. Scope & Methodology

### Scope

| Area | Covered |
|------|---------|
| API routes (`app/api/`) | Yes |
| Authentication & session handling | Yes |
| Authorization (horizontal & vertical) | Yes |
| Business logic (pricing, quantity) | Yes |
| File upload | Yes |
| Supabase Row Level Security | Yes |
| HTTP security headers | Yes |
| Third-party dependencies | Yes |
| Secrets in version control | Yes |

Testing was performed against a local development instance only; no production system was touched, and all data used was non-sensitive test data.

### Methodology

- **White-box review** — enumerated the full API surface from source (each `route.tsx` under `app/api/` maps to one path), then read every route for the two controls that matter: authentication (`auth()`) and authorization (ownership / role).
- **Dynamic testing** — confirmed each suspected issue in Burp Suite, verifying impact at the destination (database row, charged amount) rather than relying on HTTP status alone.
- **Cross-user testing** — two test accounts were used to probe horizontal access control (IDOR).
- **Automated checks** — `gitleaks` for secrets in git history; `npm audit` for vulnerable dependencies.
- **Not in scope this round** — static analysis (Semgrep) and automated DAST (OWASP ZAP), recommended as follow-up.

Full reproduction steps, proof-of-concept requests, and screenshots for every finding are maintained in the accompanying working notes (`audit-findings.md`).

### Severity ratings

Severity reflects a qualitative combination of impact and exploitability: **High** — direct financial or data impact, easily exploitable; **Medium** — meaningful security weakening or conditional impact; **Low** — limited impact, hardening, or informational.

---

## 3. Findings Summary

| # | Finding | Severity | Status |
|---|---------|----------|--------|
| 1 | Price tampering via client-supplied price | High | Fixed & verified |
| 2 | Client-only password policy (register & profile update) | Medium | Fixed & verified |
| 3 | Unused endpoint with no access control (`/api/checkout`) | Medium | Fixed & verified |
| 4 | Missing input validation (`/api/chat?after`) | Low | Fixed & verified |
| 5 | File upload Content-Type bypass (`/api/payment`) | Medium | Fixed & verified |
| 6 | No rate limiting on login | Medium | Fixed & verified |
| 7 | Missing HTTP security headers | Low | Fixed & verified |
| 8 | Vulnerable dependencies | Medium | Partially fixed (18/21) |
| 9 | Hardcoded Supabase anon key in source | Low | Assessed, remediated |

---

## 4. Detailed Findings

### F1 — Price Tampering via Client-Supplied Price (High)

**Description:** The add-to-cart endpoint (`POST /api/cart`) accepted the item price from the request body and stored it without validation; the checkout flow never recomputed it against a trusted source.

**Impact:** Any authenticated user could purchase any product for an arbitrary amount (confirmed at 1 THB in testing), causing direct financial loss.

**Remediation:** The cart endpoint no longer accepts a client-supplied price. It looks the authoritative price up server-side by item name before storing the order; unknown items are rejected.

**Status:** Fixed and verified — a tampered `price:1` request now stores the correct price.

---

### F2 — Client-Only Password Policy (Medium)

**Description:** The six-character minimum password rule was enforced only in the browser. Both `POST /api/auth/register` and `POST /api/user/update` checked for field presence but not length, so the rule could be bypassed by calling the API directly.

**Impact:** Weak passwords (as short as one character) could be set, lowering resistance to account takeover.

**Remediation:** Added a server-side minimum-length check (6 characters) to both endpoints before hashing.

**Status:** Fixed and verified — short passwords are rejected with HTTP 400 at both endpoints.

---

### F3 — Unused Endpoint With No Access Control (Medium)

**Description:** A leftover route (`/api/checkout`) from a previous Google Apps Script backend had no authentication and read the target user from the query string. The upstream service was dead, so no live data was exposed, but the endpoint accepted unauthenticated requests carrying a client-supplied identity.

**Impact:** No live data leak at the time of testing, but the route would have leaked other users' data if the upstream were restored or repointed.

**Remediation:** Deleted the dead route.

**Status:** Fixed and verified — the endpoint now returns HTTP 404.

---

### F4 — Missing Input Validation (Low)

**Description:** `GET /api/chat?after` parsed the `after` parameter with `Number()` and used the result in a query without validation; a non-numeric value produced `NaN` and an unhandled server error.

**Impact:** Low — a malformed request caused a 500 error; no data exposure.

**Remediation:** The parameter is now validated as a non-negative integer, returning HTTP 400 otherwise.

**Status:** Fixed and verified.

---

### F5 — File Upload Content-Type Bypass (Medium)

**Description:** The payment-slip upload (`POST /api/payment`) validated the file only by the client-supplied `Content-Type` header, which an attacker controls. A plain text file with a forged `image/jpeg` header was accepted and stored.

**Impact:** Medium — arbitrary non-image files could be written to the storage bucket, which with a permissive viewer could enable stored-content attacks.

**Remediation:** Upload validation now inspects the file's actual leading bytes (magic-byte signature) and accepts only genuine JPEG/PNG/GIF/WebP files; the stored filename and content type are derived from the detected type.

**Status:** Fixed and verified — a forged non-image returns HTTP 400, while genuine images upload normally.

**Residual risk:** Magic-byte validation does not stop polyglot files (a valid image header prepended to a payload). Re-encoding images server-side is recommended for defence in depth.

---

### F6 — No Rate Limiting on Login (Medium)

**Description:** The Auth.js `authorize()` callback performed no throttling, allowing unlimited login attempts and thus password brute-forcing or credential stuffing.

**Impact:** Medium — unrestricted guessing against known accounts.

**Remediation:** Added per-account throttling — five failed attempts per email within a 15-minute window; a successful login resets the counter, and locked accounts are rejected before the password check.

**Status:** Fixed and verified — attempts beyond the limit are blocked server-side, and a correct password supplied while locked is still refused.

**Residual risk:** The limiter is in-memory, so it resets on restart and is not shared across instances. A shared store (e.g. Redis) is recommended for multi-instance production deployments.

---

### F7 — Missing HTTP Security Headers (Low)

**Description:** Responses exposed `X-Powered-By: Next.js` and omitted common hardening headers.

**Impact:** Low — framework fingerprinting, plus missing clickjacking and MIME-sniffing protections.

**Remediation:** Disabled the `X-Powered-By` header and added `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy: strict-origin-when-cross-origin` for all routes.

**Status:** Fixed and verified.

---

### F8 — Vulnerable Dependencies (Medium)

**Description:** `npm audit` reported 21 known vulnerabilities in the dependency tree.

**Impact:** Medium — known vulnerabilities in third-party packages.

**Remediation:** `npm audit fix` resolved 18. The remaining three (`next`, `postcss`, `sharp`) require a Next.js v16 major upgrade and were deferred to avoid breaking changes.

**Status:** Partially fixed (18/21); the remaining three are tracked as accepted risk pending the framework upgrade.

---

### F9 — Hardcoded Supabase Anon Key in Source (Low)

**Description:** `gitleaks` flagged a JWT hardcoded in `app/lib/supabase.tsx` — the Supabase **anon (public) key**.

**Assessment:** The anon key is shipped to the browser by design; with Row Level Security enabled it cannot access other users' data, so the exposure is not exploitable. Critically, the **service role key** (which bypasses RLS) was **absent from git history** — it is correctly stored in the gitignored environment file. Distinguishing the public key from a sensitive one is the key judgment; this is a hygiene issue, not a data-exposure vulnerability.

**Remediation:** Moved the anon key to an environment variable (`NEXT_PUBLIC_SUPABASE_ANON_KEY`); the client now reads it from configuration. A history rewrite was not performed, as it is unnecessary for a public key.

**Status:** Assessed as non-exploitable; remediated for hygiene.

---

## 5. Verified Secure

The following areas were tested and found to be implemented correctly:

- **Horizontal access control (IDOR)** — user, cart, chat, and order endpoints scope all queries to the session identity; no user identifier is accepted from the client. Cross-user tampering attempts affected only the attacker's own data.
- **Vertical access control** — administrative routes enforce a role check derived from the encrypted Auth.js session token, which the client cannot forge; a normal user receives HTTP 403.
- **Supabase Row Level Security** — enabled on all tables, so the public anon key cannot read or write other users' rows.
- **Password storage** — passwords are hashed with bcrypt and salt; no plaintext storage.
- **Cross-site scripting** — no use of `dangerouslySetInnerHTML`; React's default output escaping removes the common sink.
- **Input bounds** — negative or non-integer quantities are rejected.

---

## 6. Conclusion

The Mirai Ordering System demonstrates a sound security foundation: authentication, session integrity, role enforcement, and database-level access control are correctly implemented. The assessment's principal finding was a High-severity business-logic flaw in price handling, which has been closed, along with the remaining Medium and Low issues.

Recommended next steps, in priority order:

1. Complete the Next.js v16 upgrade to clear the remaining dependency advisories (F8).
2. Move login rate limiting to a shared store before multi-instance production deployment (F6).
3. Run static analysis (Semgrep) and automated DAST (OWASP ZAP) as a follow-up round to complement the manual review.

With the High-severity flaw remediated and verified, the application's current security posture is assessed as **good** for its stage, with a clear and limited path to further hardening.

---

## Appendix — Tools

- **Burp Suite Community** — proxy, Repeater (dynamic testing and request tampering)
- **gitleaks** — secret scanning across git history
- **npm audit** — dependency vulnerability scanning
- Manual source-code review (Next.js App Router, Auth.js, Supabase)
