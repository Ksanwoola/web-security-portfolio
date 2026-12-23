# SSRF (Server-Side Request Forgery)

**Status: Complete — 7/7 labs**

SSRF tricks a server into making an HTTP request to a URL the attacker chooses, instead of the user's own browser doing it. The server often has network access and implicit trust that an external attacker doesn't — reaching internal-only admin panels, cloud metadata endpoints, or internal APIs that aren't exposed to the public internet at all.

## Labs

1. [Basic SSRF against the local server](./lab-01.md) — Apprentice
2. [Basic SSRF against another back-end system](./lab-02.md) — Apprentice
3. [Blind SSRF with out-of-band detection](./lab-03.md) — Practitioner
4. [SSRF with blacklist-based input filter](./lab-04.md) — Practitioner
5. [SSRF with filter bypass via open redirection vulnerability](./lab-05.md) — Practitioner
6. [Blind SSRF with Shellshock exploitation](./lab-06.md) — EXPERT
7. [SSRF with whitelist-based input filter](./lab-07.md) — EXPERT

---

[HTTP request smuggling labs →](../http-request-smuggling/README.md)

## Cross-cutting lessons

- A feature that fetches a user-supplied URL server-side can be redirected to `localhost`/internal addresses, reaching interfaces normally firewalled off from the public internet.
- Once inside an internal interface via SSRF, look for further actions it exposes (like a delete link) and chain them through the same SSRF parameter rather than treating the first hit as the end of the attack.
- When the internal target's address isn't known in advance, brute-force it with Intruder — a Sniper attack sweeping an octet (Burp's native Numbers generator), sorted by response length/status code, surfaces the one address that responds differently.
- Prefer Burp's native payload generators over hand-built external list files when the generator already covers the exact pattern — external file loading can silently merge entries into one payload instead of many.
- SSRF injection points aren't limited to URL parameters — any server-side feature that fetches something based on request data (including headers like `Referer`) is a candidate.
- When no response is reflected, default to Collaborator-based out-of-band detection rather than assuming a feature isn't vulnerable just because nothing visible comes back.
- Stacked naive blacklists (one on the host, one on a keyword in the path) can be defeated simultaneously in one URL — alternative IP representations for the host, percent-encoding a character for a blocked keyword in the path.
- When several filters return an identical generic error, isolate which one is firing by testing one variable at a time (e.g. a bypassed host against a harmless path) instead of guessing blind.
- Not every alternative IP representation survives every protocol layer — HTTP/2's stricter `:authority` validation can reject a form (like a bare decimal integer) that would work fine over HTTP/1.1.
- When a domain-allowlist filter can't be bypassed by spoofing the expected domain, check whether a bare relative path (no scheme/host at all) satisfies it instead — there's no domain to validate against.
- An open redirect elsewhere in the same app is a classic way to launder an SSRF payload past a domain filter: the filter only checks the URL you give it, not where that URL's response redirects to.
- A literal `&`/`=` inside a value that must survive as one `application/x-www-form-urlencoded` field has to be percent-encoded, or the server's form parser silently splits it into multiple fields — check the parsed body-parameter count if a payload seems to be getting truncated.
- A blind SSRF vector isn't limited to the one header controlling the destination URL — check whether other headers of the original request (e.g. `User-Agent`) get silently forwarded into the resulting internal request too, since that can be the only way to deliver a payload rather than just reach a target.
- When exfiltrating a value via a DNS subdomain (or similar side channel), submit it exactly as received before assuming part of it is random noise and trimming it.
- A whitelist validator and the code that actually acts on a URL can parse it with subtly different logic (different decode-counts, different handling of `username@host` credentials syntax) — probe systematically (raw target → userinfo syntax → a character that breaks parsing → that character double-encoded) to find the divergence rather than guessing a final payload directly.
