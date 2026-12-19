# Lab 30 — XSS: Reflected XSS protected by CSP, with CSP bypass

**Level:** Expert | **Status:** Solved

## Payload

```
?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

## Why it worked

Basic `<img src=1 onerror=alert(1)>` reflects unescaped but is CSP-blocked — `script-src 'self'` flatly disallows inline event handlers. The real bypass needed a second injection point: the CSP header's own `report-uri /csp-report?token=...` directive reflected `token` unescaped. A literal `;` in `token` terminates `report-uri` early and appends a brand-new `script-src-elem 'unsafe-inline'` directive. `script-src-elem` is *more specific* than `script-src` (governing only `<script>` elements) — declaring it fresh with no `'self'` fully **replaces** the fallback policy for script elements, re-enabling inline `<script>` execution despite the original `script-src 'self'` still present elsewhere in the header.

## Extra context

**Final lab of the entire XSS topic (30/30).** Lesson: check *every* directive in a CSP header for a reflected, attacker-controllable value — `report-uri`/`report-to` look like "just logging" and are easy to overlook as an attack surface.

---

[← Lab 29](./lab-29.md) · [All XSS labs](./README.md)
