# Lab 2 — SSRF: Basic SSRF against another back-end system

**Level:** Apprentice | **Status:** Solved

## No convenient hostname this time

Same "Check stock" `stockApi` injection point as [Lab 1](./lab-01.md), but this time there's no convenient hostname like `localhost` to target. The admin interface is somewhere in the `192.168.0.0/24` internal range on port 8080 — unknown in advance.

## Technique: brute-force the address with Intruder

Mark a payload position around the last IP octet:
```
http://192.168.0.§1§:8080/admin
```

Use Burp Intruder's built-in **Numbers** payload type (From 1, To 255, Step 1) and run a Sniper attack across all 255 addresses.

Sort the results by the **Length** column. Most addresses return `500` with a short, uniform length (nothing listening at that address) — one request stands out with a `200` status and a noticeably larger response length. That's the admin interface.

Load that URL in Repeater to find the same "Delete" link pattern as Lab 1 in the response, then chain it through the same `stockApi` parameter to delete `carlos`.

## Mistake hit

Initially tried generating the Intruder payload list from an externally-prepared plain-text file (numbers 1-255, one per line) via "Simple list" → "Load...". This resulted in Burp treating the entire file's contents as **one single payload string** rather than one entry per line — confirmed by "Payload count: 1" in the Payloads panel, and only 2 result rows instead of 255. Switched to Burp's native **Numbers** generator instead, which handled the range natively with no parsing ambiguity.

## General lesson

When the internal target's address isn't known in advance (no convenient hostname), use Intruder to brute-force the address space itself — a Sniper attack sweeping an octet with Burp's built-in Numbers generator, sorted by response length/status code, reliably surfaces the one address that responds differently from the rest.

Prefer Burp's native payload generators (Numbers, Dates, etc.) over hand-built external files when the generator already covers the exact pattern needed — external list loading has its own parsing quirks that can silently produce wrong results.

---

[← Lab 1](./lab-01.md) · [All SSRF labs](./README.md) · [Lab 3 →](./lab-03.md)
