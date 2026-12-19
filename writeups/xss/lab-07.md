# Lab 7 — XSS: Reflected XSS into attribute with angle brackets HTML-encoded

**Level:** Practitioner | **Status:** Solved

## Payload

```
" onmouseover="alert(1)
```

## Why it worked

Tags are blocked by the encoding, but the input lands inside an existing attribute value. Breaking out with the matching `"` and adding a new attribute (an event handler) onto the *same* tag needs no angle brackets at all.

## Extra context

**Caveat:** a self-triggered mouse event like `onmouseover` isn't guaranteed to fire for an automated victim/scanner — worth remembering for any lab that must solve with zero interaction.

---

[← Lab 6](./lab-06.md) · [All XSS labs](./README.md) · [Lab 8 →](./lab-08.md)
