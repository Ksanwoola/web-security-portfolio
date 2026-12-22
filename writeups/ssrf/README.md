# SSRF (Server-Side Request Forgery)

**Status: In progress — 1 lab solved**

SSRF tricks a server into making an HTTP request to a URL the attacker chooses, instead of the user's own browser doing it. The server often has network access and implicit trust that an external attacker doesn't — reaching internal-only admin panels, cloud metadata endpoints, or internal APIs that aren't exposed to the public internet at all.

## Labs

1. [Basic SSRF against the local server](./lab-01.md) — Apprentice

## Cross-cutting lessons

- A feature that fetches a user-supplied URL server-side can be redirected to `localhost`/internal addresses, reaching interfaces normally firewalled off from the public internet.
- Once inside an internal interface via SSRF, look for further actions it exposes (like a delete link) and chain them through the same SSRF parameter rather than treating the first hit as the end of the attack.
