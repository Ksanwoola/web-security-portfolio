# SSRF (Server-Side Request Forgery)

**Status: In progress — 3 labs solved**

SSRF tricks a server into making an HTTP request to a URL the attacker chooses, instead of the user's own browser doing it. The server often has network access and implicit trust that an external attacker doesn't — reaching internal-only admin panels, cloud metadata endpoints, or internal APIs that aren't exposed to the public internet at all.

## Labs

1. [Basic SSRF against the local server](./lab-01.md) — Apprentice
2. [Basic SSRF against another back-end system](./lab-02.md) — Apprentice
3. [Blind SSRF with out-of-band detection](./lab-03.md) — Practitioner

## Cross-cutting lessons

- A feature that fetches a user-supplied URL server-side can be redirected to `localhost`/internal addresses, reaching interfaces normally firewalled off from the public internet.
- Once inside an internal interface via SSRF, look for further actions it exposes (like a delete link) and chain them through the same SSRF parameter rather than treating the first hit as the end of the attack.
- When the internal target's address isn't known in advance, brute-force it with Intruder — a Sniper attack sweeping an octet (Burp's native Numbers generator), sorted by response length/status code, surfaces the one address that responds differently.
- Prefer Burp's native payload generators over hand-built external list files when the generator already covers the exact pattern — external file loading can silently merge entries into one payload instead of many.
- SSRF injection points aren't limited to URL parameters — any server-side feature that fetches something based on request data (including headers like `Referer`) is a candidate.
- When no response is reflected, default to Collaborator-based out-of-band detection rather than assuming a feature isn't vulnerable just because nothing visible comes back.
