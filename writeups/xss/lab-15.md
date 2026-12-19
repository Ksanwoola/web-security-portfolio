# Lab 15 — XSS: Reflected XSS into HTML context with all tags blocked except custom ones

**Level:** Practitioner | **Status:** Solved

## Payload

```
<xss id=x onfocus=alert(document.cookie) tabindex=1>
```

## Why it worked

All standard HTML tags are blocked, but non-standard/custom tag names (`<xss>`) pass straight through since they're not on any blocklist. A made-up tag has no built-in behavior, so an event-handler attribute is still needed — and it still has to fire automatically. `tabindex` makes an otherwise non-focusable custom element focusable; combined with `onfocus` and the browser's auto-focus-on-load behavior, it fires with zero interaction.

## Extra context

Delivered via `<script>location='...'</script>` — a simpler alternative to an iframe when the payload fires on normal page load with no further trigger needed.

---

[← Lab 14](./lab-14.md) · [All XSS labs](./README.md) · [Lab 16 →](./lab-16.md)
