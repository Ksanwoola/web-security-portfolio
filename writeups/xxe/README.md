# XML external entity (XXE) injection

**Status: In progress — 3/9 labs solved**

## What makes this category different

XXE bugs live wherever an application parses XML you control — a "submit as XML" form, an API body, or a file format that's secretly XML under the hood (SVG, some Office formats). The payload is always some variation of declaring a malicious external entity in a `DOCTYPE` and referencing it somewhere in the document body. What changes between labs is how you get the result back out: directly reflected, via SSRF to an internal service, or — in the harder labs — fully blind, needing out-of-band exfiltration.

## Labs

1. [Exploiting XXE using external entities to retrieve files](./lab-01.md) — Apprentice
2. [Exploiting XXE to perform SSRF attacks](./lab-02.md) — Apprentice
3. [Blind XXE with out-of-band interaction](./lab-03.md) — Practitioner

## Cross-cutting lessons

- The XML declaration (`<?xml version="1.0" encoding="UTF-8"?>`) must stay complete and untouched — the `DOCTYPE` goes on its own line after it, never merged into it.
- Keep the application's expected XML structure/tag names intact; only substitute the entity reference into the one field that's actually reflected back.
- `/etc/passwd` is the standard file-read proof-of-concept target — it's always present and world-readable, but contains no passwords (those are in root-only `/etc/shadow`).
- Direct (non-blind) XXE labs solve automatically the moment the targeted content round-trips back in a response — no separate submission step.
- A `SYSTEM` entity isn't limited to `file://` paths — pointing it at an internal-only URL (like a cloud metadata endpoint) turns XXE into SSRF, with the vulnerable server making the request on your behalf.
- When a sink gives no visible response signal, switch to out-of-band detection (Burp Collaborator) rather than assuming the sink isn't vulnerable — same approach as blind SQL injection.

---

[← Back to all topics](../../README.md)
