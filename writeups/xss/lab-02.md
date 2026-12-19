# Lab 2 — XSS: Stored XSS into HTML context with nothing encoded

**Level:** Apprentice | **Status:** Solved

## Payload

```
<script>alert('XSS')</script>
```

## Why it worked

Same as Lab 1, but submitted via a blog comment and persisted — it fires on *every later page load*, not just the submitting request.

## Extra context

**Reflected vs. stored, the practical difference:** a reflected payload only has to work in the response to your own request; a stored payload has to still be there — and still execute — when the page is loaded again later. Always reload the page after submitting a stored payload rather than expecting it to fire on submission itself.

---

[← Lab 1](./lab-01.md) · [All XSS labs](./README.md) · [Lab 3 →](./lab-03.md)
