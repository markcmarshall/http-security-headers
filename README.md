# http-security-headers

The practical reference for HTTP security headers in web projects.

> Open resource from [Inference Security](https://inferencesecurity.ai) — AI security for teams building with AI.

Most guides give you the values. This one explains why — including the
non-obvious ones, the counterintuitive ones, and the ones most implementations
get wrong.

Ready-to-use templates for [Cloudflare Pages](templates/cloudflare-pages/_headers),
[Nginx](templates/nginx/security.conf), and [Apache](templates/apache/.htaccess).

Expected scores with the full suite applied: **A+ on securityheaders.com**,
**115+ on Mozilla Observatory**. See [SCORING.md](SCORING.md) for what drives
those scores and what the unavoidable deductions are.

---

## The Headers

### Strict-Transport-Security

```
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

Forces browsers to use HTTPS for your domain for the duration of `max-age`
(in seconds). 63072000 is two years.

**`includeSubDomains`** applies HSTS to every subdomain. Before setting this,
verify that all your subdomains are HTTPS-ready. Once this propagates, an HTTP
subdomain will be unreachable to users who have seen the header.

**`preload`** submits your domain to the browser preload lists maintained by
Chrome, Firefox, Safari, and Edge. Users who have never visited your site will
still be forced to HTTPS from their first request. This makes HSTS meaningful
before any user session exists.

Preload is permanent. Removal takes months and requires an explicit opt-out
submission. Set it if you are committing to HTTPS permanently — which you
should be.

---

### X-Content-Type-Options

```
X-Content-Type-Options: nosniff
```

Prevents browsers from MIME-sniffing a response away from the declared
`Content-Type`. Without this, a browser might execute a response declared as
`text/plain` if it looks like JavaScript.

No tradeoffs. No downside. Always set it.

---

### X-Frame-Options

```
X-Frame-Options: DENY
```

Prevents your page from being loaded in an `<iframe>`, `<frame>`, or
`<object>`. Blocks clickjacking attacks where an attacker overlays your page
inside a frame on a malicious site.

`DENY` blocks all framing. `SAMEORIGIN` allows framing from the same origin
only. Use `DENY` unless you have an explicit reason to allow same-origin
framing.

`frame-ancestors 'none'` in your CSP does the same thing for modern browsers
and scores better on Observatory. Keep both for legacy browser coverage.

---

### X-Permitted-Cross-Domain-Policies

```
X-Permitted-Cross-Domain-Policies: none
```

Blocks Flash and Adobe Acrobat from reading your content via cross-domain
policy files (`crossdomain.xml`). Flash is dead. The attack surface is not.

Enterprise environments still run browser plugins that respect this header.
It costs nothing to set.

---

### X-DNS-Prefetch-Control

```
X-DNS-Prefetch-Control: off
```

Stops browsers from speculatively resolving DNS for links on your page before
a user clicks them. Minor privacy improvement — it prevents your visitors'
browsing patterns from leaking via DNS prefetch.

For most sites the performance impact of disabling prefetch is negligible.

---

### X-XSS-Protection

```
X-XSS-Protection: 0
```

Set this to `0`. Not `1`. Not `1; mode=block`.

The XSS auditor this header controlled was removed from Chrome in version 78
and was never implemented in Firefox. It exists only in older Safari and
Internet Explorer.

Setting it to `1; mode=block` can introduce new XSS vulnerabilities in those
old browsers — the filter has known bypass techniques and blocking behavior
can be exploited to extract page content. Explicitly disabling it with `0`
removes those risks without sacrificing anything in modern browsers.

---

### Referrer-Policy

```
Referrer-Policy: no-referrer
```

Controls how much of the referring URL browsers include in the `Referer` header
on outbound requests from your site.

`no-referrer` sends nothing. Users clicking links from your site reveal no
referrer to the destination. This is the strictest option.

**When to use a different value:** If you need referrer data in server logs or
analytics tools that rely on the HTTP header, use
`strict-origin-when-cross-origin` instead. This sends the full URL for
same-origin requests and only the origin for cross-origin requests. It is the
browser default for most modern browsers and a reasonable choice when you need
referrer data without leaking full paths cross-origin.

If you use Cloudflare Web Analytics, referrer data is captured at the CDN
layer. The HTTP header is not needed.

---

### Cross-Origin-Opener-Policy

```
Cross-Origin-Opener-Policy: same-origin
```

Prevents other origins from getting a JavaScript handle to your window object
via `window.open()` or `<a target="_blank">`. Without this, a page you open
in a new tab can reference your window and run scripts against it.

`same-origin` is the strictest setting. No practical downside for a site that
does not intentionally share a browsing context with cross-origin pages.

---

### Cross-Origin-Embedder-Policy

```
Cross-Origin-Embedder-Policy: credentialless
```

Controls which cross-origin resources can be loaded. This header is required to
enable `SharedArrayBuffer` and high-precision timers (used by some security
exploits), so browsers require it before granting access to those APIs.

**`credentialless` vs `require-corp`:**

`require-corp` blocks any cross-origin resource that does not explicitly opt in
via `Cross-Origin-Resource-Policy`. This is stricter but will silently break
third-party embeds, fonts, images, and scripts that have not set that header.

`credentialless` allows cross-origin resources to load but strips credentials
(cookies, client certificates) from those requests. It is meaningfully more
permissive than `require-corp` while still enabling `SharedArrayBuffer`. Use
`credentialless` unless you have a specific reason to require explicit opt-in
from every cross-origin resource.

---

### Cross-Origin-Resource-Policy

```
Cross-Origin-Resource-Policy: same-origin
```

Prevents your resources from being loaded by other origins. Without this, any
site can embed your images, scripts, or other assets in their pages.

`same-origin` restricts loading to the same origin. `same-site` allows loading
from the same site across subdomains. `cross-origin` allows any origin — use
this only for resources intentionally served as public embeddable assets (CDN
content, open APIs).

---

### Permissions-Policy

```
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=(), serial=(), bluetooth=(), gamepad=(), midi=(), xr-spatial-tracking=(), magnetometer=(), gyroscope=(), accelerometer=(), idle-detection=(), display-capture=(), interest-cohort=()
```

Disables browser APIs your site does not use. Empty parentheses `()` mean
denied for all origins including the page itself.

Disable everything you are not using. If you later need one, add it
explicitly.

**`interest-cohort=()`** explicitly opts your site out of Google's FLoC and
Topics API — the browser-side ad targeting system. This is a meaningful privacy
signal for visitors and costs nothing. Include it even though FLoC was
discontinued; Topics is its successor and uses the same opt-out mechanism.

---

### Content-Security-Policy

```
Content-Security-Policy: default-src 'none'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; script-src 'self'; connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests
```

The highest-impact header. CSP defines what your page is allowed to load and
where it can connect. Everything not on the allowlist is blocked.

**Build up from `default-src 'none'`.** Start locked down and open only what
you need. This is more reliable than starting open and trying to tighten later.

| Directive | Value | Notes |
|---|---|---|
| `default-src 'none'` | blocks everything by default | Worth +10 on Mozilla Observatory |
| `style-src 'self' 'unsafe-inline'` | allows self-hosted CSS and inline styles | Observatory does not penalize `unsafe-inline` in `style-src`, only in `script-src` |
| `img-src 'self' data:` | allows self-hosted images and inline SVG data URIs | Add external image origins explicitly if needed |
| `script-src 'self'` | allows self-hosted scripts only | Never use `'unsafe-inline'` or `'unsafe-eval'` in `script-src` |
| `connect-src 'self'` | allows fetch/XHR to same origin only | Add external API origins explicitly |
| `base-uri 'self'` | prevents `<base>` tag injection attacks | Always set this |
| `form-action 'self'` | prevents forms from submitting to external origins | Set to `'none'` if your site has no forms |
| `frame-ancestors 'none'` | blocks your page from being framed | Preferred over X-Frame-Options in modern browsers |
| `upgrade-insecure-requests` | upgrades HTTP subresource requests to HTTPS | Belt-and-suspenders alongside HSTS |

**Common additions by platform:**

```
# Cloudflare Web Analytics
script-src 'self' https://static.cloudflareinsights.com
connect-src 'self' https://cloudflareinsights.com

# Google Fonts
style-src 'self' 'unsafe-inline' https://fonts.googleapis.com
font-src 'self' https://fonts.gstatic.com

# Plausible Analytics
script-src 'self' https://plausible.io
connect-src 'self' https://plausible.io
```

**What `'unsafe-inline'` in `script-src` means:** it allows inline
`<script>` tags and event handlers, which defeats most XSS protection CSP
provides. Never use it in `script-src`. Move inline scripts to external files.

---

## Templates

Ready-to-use header files:

- [Cloudflare Pages](templates/cloudflare-pages/_headers) — `_headers` file in site root
- [Nginx](templates/nginx/security.conf) — include in `server {}` block
- [Apache](templates/apache/.htaccess) — requires `mod_headers`

All templates use the full suite above. Adjust `Content-Security-Policy`
`script-src` and `connect-src` for your actual origins before deploying.

---

## Verification

After deploying, run immediately:

```bash
DOMAIN="yourdomain.com"

curl -sI "https://$DOMAIN" | grep -i \
  "content-security-policy\|strict-transport\|x-frame\|x-content-type\|cross-origin\|permissions-policy\|referrer"
```

Then check your scores:

- [securityheaders.com](https://securityheaders.com) — target: A+
- [Mozilla Observatory](https://observatory.mozilla.org) — target: 115+

See [SCORING.md](SCORING.md) for what each score means and what the
unavoidable deductions are.
