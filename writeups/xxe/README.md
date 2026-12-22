# XML external entity (XXE) injection

**Status: Complete — 9/9 labs**

## What makes this category different

XXE bugs live wherever an application parses XML you control — a "submit as XML" form, an API body, or a file format that's secretly XML under the hood (SVG, some Office formats). The payload is always some variation of declaring a malicious external entity in a `DOCTYPE` and referencing it somewhere in the document body. What changes between labs is how you get the result back out: directly reflected, via SSRF to an internal service, or — in the harder labs — fully blind, needing out-of-band exfiltration.

## Labs

1. [Exploiting XXE using external entities to retrieve files](./lab-01.md) — Apprentice
2. [Exploiting XXE to perform SSRF attacks](./lab-02.md) — Apprentice
3. [Blind XXE with out-of-band interaction](./lab-03.md) — Practitioner
4. [Blind XXE with out-of-band interaction via XML parameter entities](./lab-04.md) — Practitioner
5. [Exploiting blind XXE to exfiltrate data using a malicious external DTD](./lab-05.md) — Practitioner
6. [Exploiting blind XXE to retrieve data via error messages](./lab-06.md) — Practitioner
7. [Exploiting XInclude to retrieve files](./lab-07.md) — Practitioner
8. [Exploiting XXE via image file upload](./lab-08.md) — Practitioner
9. [Exploiting XXE to retrieve data by repurposing a local DTD](./lab-09.md) — EXPERT

## Cross-cutting lessons

- The XML declaration (`<?xml version="1.0" encoding="UTF-8"?>`) must stay complete and untouched — the `DOCTYPE` goes on its own line after it, never merged into it.
- Keep the application's expected XML structure/tag names intact; only substitute the entity reference into the one field that's actually reflected back.
- `/etc/passwd` is the standard file-read proof-of-concept target — it's always present and world-readable, but contains no passwords (those are in root-only `/etc/shadow`).
- Direct (non-blind) XXE labs solve automatically the moment the targeted content round-trips back in a response — no separate submission step.
- A `SYSTEM` entity isn't limited to `file://` paths — pointing it at an internal-only URL (like a cloud metadata endpoint) turns XXE into SSRF, with the vulnerable server making the request on your behalf.
- When a sink gives no visible response signal, switch to out-of-band detection (Burp Collaborator) rather than assuming the sink isn't vulnerable — same approach as blind SQL injection.
- If regular external entities get blocked by a filter, try XML parameter entities (`%name;`, declared and referenced only inside the DTD) — a syntactically distinct path to the same external-fetch behavior that often slips past naive blocklists.
- A blind sink with no reflection can still exfiltrate data via a malicious external DTD that chains two entities (read a file, then fetch a URL built from it) — and judge success by the out-of-band hit, not by the HTTP response, since a parser can act on malicious entities and still return an unrelated error afterward.
- A blind sink can also leak data with zero OOB infrastructure: force a parse-time error whose message echoes the leaked content (feed a file's contents into a path the parser is guaranteed to fail to open), then read the error text in the response.
- Read Java exception messages character-for-character when debugging — they usually name exactly what was malformed (a leftover placeholder, a missing prefix, a malformed hostname).
- When attacker input is embedded into a server-side XML document rather than submitted as the whole document, DOCTYPE-based techniques don't apply — use XInclude instead, which works inline from inside a single element with no DOCTYPE at all.
- "Image upload" features are a disguised-XML attack surface whenever the processing library parses vector formats (SVG) that are secretly XML.
- When rendering leaked text visually for exfiltration, explicitly set font, spacing, and position — default rendering often overlaps or clips characters, turning a working exploit into an unreadable result.
- With zero outbound network access, check for DTDs already present on the server's filesystem (e.g. GNOME's `docbookx.dtd`) — redeclare one of their entities before referencing the real file, exploiting XML's "first declaration wins" rule to repurpose it.
- Parameter entity references (`%name;`) and declarations (`<!ENTITY % name ...>`) have opposite whitespace rules — no space after `%` in a reference, a required space in a declaration.

---

[← Back to all topics](../../README.md)
