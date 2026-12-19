# Lab 1 — XSS: Reflected XSS into HTML context with nothing encoded

**Level:** Apprentice | **Status:** Solved

## Payload

```
<script>alert(1)</script>
```

## Why it worked

No encoding at all on reflection — the tag is parsed and executed as-is. The starting point every other XSS lab complicates in some way.

---

[All XSS labs](./README.md) · [Lab 2 →](./lab-02.md)
