# Lab 4 — XSS: DOM XSS in innerHTML sink using source location.search

**Level:** Apprentice | **Status:** Solved

## Payload

```
<img src=x onerror=alert(1)>
```

## Why it worked

`innerHTML` never executes injected `<script>` tags at all — but it does render element markup, so an event-handler tag still fires. A bare `<svg onerror=...>` was tried first and did nothing: `onerror` only fires on an actual failed resource load, and there's nothing to fail. `<img src=x>` guarantees the load fails (`x` isn't a real image), reliably triggering `onerror`.

---

[← Lab 3](./lab-03.md) · [All XSS labs](./README.md) · [Lab 5 →](./lab-05.md)
