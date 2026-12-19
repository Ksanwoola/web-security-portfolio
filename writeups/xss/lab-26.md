# Lab 26 — XSS: Reflected XSS with AngularJS sandbox escape and CSP

**Level:** Expert | **Status:** Solved

## Payload

```
<script>location='https://LAB-ID.web-security-academy.net/?search=%3Cinput%20id=x%20ng-focus=$event.composedPath()|orderBy:%27(z=alert)(document.cookie)%27%3E#x';</script>
```

## Why it worked

Builds on the previous lab's sandbox-escape technique, now also defeating CSP. The URL's trailing `#x` fragment matches the injected `<input id=x>`'s id, auto-focusing it on page load with zero interaction. That focus fires `ng-focus`, running `(z=alert)(document.cookie)` — pure AngularJS expression syntax (assignment + invocation), not `eval`/`Function()`. Because it runs inside AngularJS's own already-loaded, CSP-permitted interpreter rather than creating a new script-execution context, CSP never sees anything to block.

## Extra context

**Mistake corrected:** first submitted this as a plain blog comment, which just rendered as inert literal text — the vulnerability is in the blog's **search** feature, so it had to be routed through the exploit server (required for any reflected, not stored, XSS lab).

---

[← Lab 25](./lab-25.md) · [All XSS labs](./README.md) · [Lab 27 →](./lab-27.md)
