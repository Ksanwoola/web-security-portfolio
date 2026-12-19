# Lab 3 — XSS: DOM XSS in document.write sink using source location.search

**Level:** Apprentice | **Status:** Solved

## Payload

```
'"><svg onload=alert(1)>'
```

## Why it worked

Client-side JS writes the URL's query string straight into the page via `document.write()` with no sanitization. This is entirely client-side — the server did nothing wrong; the page's own script reads `location.search` and writes it unescaped into the DOM.

---

[← Lab 2](./lab-02.md) · [All XSS labs](./README.md) · [Lab 4 →](./lab-04.md)
