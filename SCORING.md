# Scoring Guide

Expected scores with the full header suite from this repo applied.

---

## securityheaders.com

**Target: A+**

securityheaders.com grades based on which headers are present. The full suite
in this repo satisfies every check it runs. A+ is achievable on any platform
with no exceptions.

**What it checks:**

| Header | Required for A+ |
|---|---|
| Strict-Transport-Security | Yes |
| Content-Security-Policy | Yes |
| X-Content-Type-Options | Yes |
| X-Frame-Options | Yes |
| Referrer-Policy | Yes |
| Permissions-Policy | Yes |

Cross-Origin headers (COOP, COEP, CORP) are not graded by securityheaders.com
but are included in this suite because they meaningfully reduce attack surface.

---

## Mozilla Observatory

**Target: 115+**

Mozilla Observatory grades on a 130-point scale. The full suite consistently
scores 115–125 depending on your CSP configuration. A perfect 130 requires
Subresource Integrity on every external script — see the deduction below.

**Score breakdown with this suite:**

| Check | Points | Notes |
|---|---|---|
| Content-Security-Policy | +25 | `default-src 'none'` earns the maximum |
| Cookies (SameSite, Secure, HttpOnly) | +10 | Only applies if your site sets cookies |
| Cross-origin requests (CORP) | +5 | Covered by `Cross-Origin-Resource-Policy` |
| Redirection (HTTPS) | +10 | Covered by HSTS + `upgrade-insecure-requests` |
| Referrer Policy | +5 | Covered |
| Strict-Transport-Security | +10 | 2-year `max-age` required for full points |
| Subresource Integrity | +5 | See deduction note below |
| X-Content-Type-Options | +5 | Covered |
| X-Frame-Options | +5 | Covered by `frame-ancestors 'none'` in CSP |

**The unavoidable −5: Subresource Integrity**

Observatory awards +5 for SRI on external scripts. SRI requires a
`integrity="sha256-..."` attribute on every `<script>` and `<link>` tag that
loads from an external origin.

Most analytics scripts (Cloudflare Web Analytics, Plausible, etc.) serve from
CDNs that rotate their file contents, making static SRI hashes impractical.
The −5 deduction is unavoidable unless you self-host every external script.

If your site loads no external scripts at all, SRI is not applicable and
Observatory does not penalize you.

**Achieving 125+:**

The full suite in this repo reliably hits 115–120 for sites with external
analytics scripts. To push above 120:

1. Self-host your analytics script and add a static SRI hash — earns the +5
2. Tighten `script-src` to a specific nonce or hash instead of `'self'` — can
   earn additional CSP points if Observatory's grader recognizes the pattern

For most sites, 115–120 is the practical ceiling without significant
infrastructure changes. It still outscores the vast majority of production
sites on the internet.

---

## What These Scores Mean

**A+ on securityheaders.com** means your response headers include the full
modern security suite. It does not grade your application's internal security —
only what the server sends.

**115+ on Mozilla Observatory** means your CSP is meaningfully restrictive
(`default-src 'none'`), your transport security is configured correctly, and
your headers are set. The Observatory score correlates more closely with
real-world attack surface reduction than the securityheaders grade.

Neither score is a security audit. They measure header configuration, not
application behavior. A site with a perfect Observatory score can still have
SQL injection, broken auth, or exposed secrets. Use these scores as a baseline
floor, not a security certification.
