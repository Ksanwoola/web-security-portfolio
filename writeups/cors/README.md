# Cross-origin resource sharing (CORS)

**Status: Complete — 3/3 labs**

## What makes this category different

CORS misconfigurations aren't about injecting anything — the "payload" is just a legitimate cross-origin `fetch()` call. The vulnerability is entirely in the server's *response headers*: whether it's too permissive about which origins it lets read a response, and whether it allows credentials (cookies) along with that.

The normal rule is simple: a request can go out cross-origin, but the sending page can't read the response unless the server explicitly allows it via `Access-Control-Allow-Origin`. Every lab in this topic is some variation of the server getting that check wrong.

## Labs

Click into each lab for the payload, why it worked, and the debugging story — then use **Next →** at the bottom to keep going.

1. [CORS vulnerability with basic origin reflection](./lab-01.md) — Apprentice
2. [CORS vulnerability with trusted null origin](./lab-02.md) — Apprentice
3. [CORS vulnerability with trusted insecure protocols](./lab-03.md) — Expert

## Cross-cutting lessons

- The exploit server's Body field runs as the literal HTTP response — plain JavaScript with no `<script>` tags is just inert text to the browser. Always confirm a payload actually *executed* (DevTools Network tab on a self-test), not just that the exploit page *loaded*.
- `Access-Control-Allow-Credentials: true` is what makes a reflected-origin CORS bug exploitable for session-authenticated data, not just public endpoints — check for it alongside the ACAO header.
- A non-2xx status on the exfiltration request itself (e.g. hitting `/log/<value>` on the exploit server) doesn't mean the value wasn't captured — the request still gets logged even if the exploit server has no real route to serve it.
- A sandboxed iframe with no `allow-same-origin` forces its content to run with origin `null` — the standard way to exploit a CORS config that specifically trusts the literal `null` origin. Pair it with `srcdoc` to get inline script running inside that sandbox without needing a second hosted page.
- A CORS config that trusts a domain "regardless of protocol" is exploitable even without a real MITM position, if some other bug (like an XSS on an insecure subdomain) can get attacker JS running there — and Chrome's own HTTPS-upgrade bookkeeping can sometimes be raced to force a plain-HTTP load of a URL that would otherwise get silently upgraded.

---

[← Back to all topics](../../README.md)
