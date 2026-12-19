# Lab 9 — XSS: Reflected XSS into a JavaScript string with angle brackets HTML encoded

**Level:** Practitioner | **Status:** Solved

## Payload

```
';alert(document.cookie)//
```

## Why it worked

First lab where the injection point is inside an actual `<script>` block's string literal (`var searchTerm = 'INPUT';`), not HTML or an attribute — angle-bracket encoding is irrelevant since no tags are needed. Close the open string with `'`, write a real statement, then comment out the remainder of the line.

## Extra context

**Mistakes corrected:** first tried `' javascript:alert(document.cookie)` — conflating the `javascript:` URI technique (for URL/attribute sinks) with a JS-string-breakout context, where `javascript:` means nothing. Then tried retyping the whole surrounding declaration instead of supplying only the piece that fills the gap.

---

[← Lab 8](./lab-08.md) · [All XSS labs](./README.md) · [Lab 10 →](./lab-10.md)
