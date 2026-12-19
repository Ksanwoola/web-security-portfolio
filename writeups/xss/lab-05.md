# Lab 5 — XSS: DOM XSS in jQuery anchor href attribute sink using location.search source

**Level:** Apprentice | **Status:** Solved

## Payload

```
javascript:alert(document.cookie)
```

## Why it worked

The sink builds a link's `href` directly from the query string. A `javascript:` URI runs as code the moment the link is clicked — this needs a victim click, unlike `onload`/`onerror`, which fire automatically.

---

[← Lab 4](./lab-04.md) · [All XSS labs](./README.md) · [Lab 6 →](./lab-06.md)
