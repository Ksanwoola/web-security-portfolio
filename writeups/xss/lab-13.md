# Lab 13 — XSS: Reflected DOM XSS

**Level:** Practitioner | **Status:** Solved

## Payload

```
\"-alert(1)}//
```

## Why it worked

The search term is reflected inside a JSON-like object literal embedded in a `<script>` block and evaluated as code — a fourth, distinct sink family alongside plain HTML, attributes, and JS-string-literals. `\"` escapes out of the embedded string, `-alert(1)` turns the remainder into a live JS expression, `}` closes the enclosing object, `//` comments out any trailing original code.

---

[← Lab 12](./lab-12.md) · [All XSS labs](./README.md) · [Lab 14 →](./lab-14.md)
