# Lab 16 — XSS: Reflected XSS with some SVG markup allowed

**Level:** Practitioner | **Status:** Solved

## Payload

```
<svg><animatetransform onbegin=alert(1) attributeName=transform>
```

## Why it worked

The WAF here blocks most tags but misses some SVG tags and events. Found mostly via Burp tooling: confirmed bare `<svg>` passed cleanly, then used Repeater to test `<animate>`-based variants from PortSwigger's own XSS cheat sheet — all blocked (`400 "Tag is not allowed"`). Escalated to Burp Intruder (Sniper) to batch-test the remaining SVG sub-tag variants (`animatemotion`, `animatetransform`, `set`) in one pass — `animatetransform` was the one that got through.

## Extra context

**Side mistake:** the cheat sheet's "Copy events to clipboard" button was used instead of "Copy payloads to clipboard," pasting bare event names (not full payloads) into Intruder's payload list on the first attempt — producing meaningless all-200 results.

---

[← Lab 15](./lab-15.md) · [All XSS labs](./README.md) · [Lab 17 →](./lab-17.md)
