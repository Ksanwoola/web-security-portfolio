# Lab 17 — XSS: Reflected XSS in canonical link tag

**Level:** Practitioner | **Status:** Solved

## Payload

```
?%27accesskey=%27x%27onclick=%27alert(1)
```

## Why it worked

The app builds a self-referencing `<link rel="canonical" href='...'>` on the home page by reflecting its own current URL's raw, still-percent-encoded query string back into the href, wrapped in **single** quotes — with only angle brackets escaped. The entire raw query string is reflected, so no `key=` parameter name prefix at all.

## Extra context

**Mistakes corrected:** first tried the payload on an individual post's `postId` parameter (server-side validated, dead end — the vulnerable reflection is on the home page); then tried a double-quote breakout, which failed because the template actually uses single quotes. The trigger (`accesskey`+`onclick`) is **Chrome-only** — Google Chrome was installed in the VM specifically for this lab's PoC step.

---

[← Lab 16](./lab-16.md) · [All XSS labs](./README.md) · [Lab 18 →](./lab-18.md)
