# Security Assessments

Security audits I carried out on real web applications. Each audit includes a
formal report, my working notes, and screenshots that prove each finding and
each fix.

A **security assessment** (or audit) is a planned test of an application to find
weaknesses before an attacker does. I read the source code, test the running
app, and then write down what is wrong, how serious it is, and how to fix it.

## Assessments

### 1. Mirai Ordering System

A web app for pre-ordering textile products from the brand Mirai. Built with
Next.js, Auth.js and Supabase.

- **Date:** November 2026
- **Type:** white-box code review + dynamic testing on a local development build
- **Authorization:** carried out with the owner's permission. All findings were
  fixed before this report was made public, and the owner agreed to its
  publication.
- **Result:** 9 findings (1 High, 5 Medium, 3 Low). All 9 were remediated.

The most serious problem was **price tampering**: the server trusted the price
sent by the browser, so any logged-in user could order a product for 1 THB.

| # | Finding | Severity | Status |
| - | ------- | -------- | ------ |
| 1 | Price tampering via client-supplied price | High | Fixed and verified |
| 2 | Password rules checked only in the browser | Medium | Fixed and verified |
| 3 | Unused endpoint with no access control | Medium | Fixed and verified |
| 4 | Missing input validation | Low | Fixed and verified |
| 5 | File upload type check can be bypassed | Medium | Fixed and verified |
| 6 | No rate limit on login | Medium | Fixed and verified |
| 7 | Missing HTTP security headers | Low | Fixed and verified |
| 8 | Vulnerable dependencies | Medium | Partly fixed (18 of 21) |
| 9 | Public Supabase key in source history | Low | Assessed, cleaned up |

[Full report](mirai-ordering/report.md) | [Working notes](mirai-ordering/audit-findings.md)

### 2. minxag

My own personal productivity web app (focus timer, to-do list, calendar, habits,
notes and more), with a built-in AI assistant. Built with Vite, React,
TypeScript, Supabase and a Groq language model.

- **Date:** December 2026
- **Type:** white-box code review + dynamic testing on the live app
- **Authorization:** I built and own this app.
- **Result:** 10 findings (2 Medium, 1 Low-Medium, 7 Low or Info). 8 fixed and
  verified, 1 accepted as a design choice, 1 assessed as low risk.
- **Re-check:** 17 December 2026, after two new pages (Daily plan, Collection)
  were added. The new tables and all four storage policies were verified. No
  new findings.

The most serious problems were in the **AI assistant**. It could change the
user's data through tool calls, with no confirmation step. It also followed
instructions hidden inside the user's own notes (**prompt injection**). In one
test, a note that looked like a cookie recipe made the assistant delete every
to-do, when the user had only asked it to summarize their notes.

| # | Finding | Severity | Status |
| - | ------- | -------- | ------ |
| 1 | Prompt injection runs actions the user did not ask for | Medium | Fixed and verified |
| 2 | No confirmation before destructive AI actions | Medium | Fixed and verified |
| 3 | No rate limit on the AI | Low-Medium | Fixed (basic) |
| 4 | Missing HTTP security headers | Low | Fixed and verified |
| 5 | Edge Function allows requests from any website (CORS `*`) | Low | Fixed and verified |
| 6 | Edge Function reveals environment variable names | Low / Info | Fixed |
| 7 | "Sealed" letters are only hidden in the browser | Low | Accepted (design choice) |
| 8 | Backup import checks very little | Low / Info | Fixed |
| 9 | Development script ships in production | Info | Fixed and verified |
| 10 | Dependency advisories | Low | Assessed, build tools fixed |

[Full report](minxag/report.md) | [Working notes](minxag/audit-findings.md)

## Methodology

[METHODOLOGY.md](METHODOLOGY.md) describes the process I follow in every audit.
It covers 14 areas, from finding the attack surface to testing AI features. For
each area it explains what to check, why it matters, and how to test it.

## Key terms

- **White-box testing** - testing with full access to the source code.
- **Dynamic testing** - testing the app while it runs, by sending real requests
  (for example with Burp Suite).
- **Finding** - one security problem found during the audit.
- **Severity** - how serious a finding is. **High** means direct money or data
  loss that is easy to cause. **Medium** means a real weakness, or harm that
  needs certain conditions. **Low** and **Info** mean small impact or extra
  hardening.
- **Remediated** - the problem has been dealt with. **Verified** means I tested
  again after the fix and confirmed the attack no longer works.
- **Row Level Security (RLS)** - a database rule in Supabase that limits each
  user to their own rows.
- **Prompt injection** - hiding instructions in text that an AI model reads, so
  that the model follows them instead of the user.

## What each folder contains

| File | Purpose |
| ---- | ------- |
| `report.md` | The formal report: summary, scope, every finding with its impact and fix, and the things that were already done well. |
| `audit-findings.md` | My working notes: exact steps to reproduce each finding, the requests I sent, and the results before and after the fix. |
| `images/` | Screenshots used as evidence in the report and notes. |

## Tools

Burp Suite, curl, gitleaks (scans git history for leaked secrets), npm audit
(checks libraries for known vulnerabilities), and the Supabase dashboard.

## Responsible disclosure

- I only test applications that I own or have written permission to test.
- Testing used test accounts and non-sensitive test data.
- A report becomes public only after every serious finding is fixed, and only
  with the owner's agreement.
- No real user data or secrets appear in this repository.

## Related repositories

- [Security-Notes](https://github.com/pridelique/Security-Notes) - my study
  notes on web security topics.
- [CTF-writeups](https://github.com/pridelique/CTF-writeups) - my solutions to
  CTF competitions and practice labs.
