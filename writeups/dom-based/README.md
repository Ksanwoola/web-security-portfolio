# DOM-based vulnerabilities

**Status: Complete — 7/7 labs**

## What makes this category different

Every other topic in this repo so far involves a server doing something wrong — reflecting input unsanitized, misconfiguring a defense, trusting the wrong header. DOM-based vulnerabilities are different: **the server does nothing wrong at all.** The entire bug lives in client-side JavaScript that reads a "source" it shouldn't trust (`location.search`, `location.hash`, `document.referrer`, `postMessage` data, `document.cookie`, ...) and writes it unsanitized into a dangerous "sink" (`innerHTML`, `document.write`, `eval`, `location.href`, an iframe's `src`, ...).

This topic's full scope (per the Academy sidebar) is much broader than just `postMessage`-based XSS — it also covers Open redirection, Cookie manipulation, JavaScript injection, Document-domain manipulation, WebSocket-URL poisoning, Link manipulation, Ajax request-header manipulation, Local file-path manipulation, Client-side SQL/XPath/JSON injection, HTML5-storage manipulation, DOM-data manipulation, Denial of service, and DOM clobbering. Labs get added here as they're solved.

## Labs

Click into each lab for the payload, why it worked, and the debugging story — then use **Next →** at the bottom to keep going.

1. [DOM XSS using web messages](./lab-01.md)
2. [DOM XSS using web messages and a JavaScript URL](./lab-02.md)
3. [DOM XSS using web messages and JSON.parse](./lab-03.md)
4. [DOM-based open redirection](./lab-04.md)
5. [DOM-based cookie manipulation](./lab-05.md)
6. [Exploiting DOM clobbering to enable XSS](./lab-06.md) — Expert
7. [Clobbering DOM attributes to bypass HTML filters](./lab-07.md) — Expert

## Cross-cutting lessons

- **For any `postMessage`/web-message vulnerability**, check two things independently: does the listener validate `e.origin` at all, and what sink does the message data land in (`innerHTML`, `location.href`, an iframe `src`, ...)? The sink determines the payload shape.
- **A client-side filter built on `indexOf`/`includes` is a substring-presence check, not a position or format check.** If a filter just checks a substring "appears somewhere," look for a way to include it harmlessly (after a comment delimiter, in an unused part of the string) while the real payload does something else entirely.
- **The URL fragment (`#...`) is never sent to the server.** When a client-side sink reads the full `window.location`/`location.href`, but the obvious query-parameter injection point is validated server-side, move the payload into the fragment instead — it still reaches the client-side JS, but is invisible to any server-side check.
- **Every lab instance and its exploit server get a freshly-allocated, unique subdomain ID each time.** Never reuse a domain or exploit-server ID copied from an earlier lab/session, even if the lab type looks identical — always re-copy both fresh from the currently-open tabs.
- **A `JSON.parse(e.data)` listener needs genuinely valid JSON**, or it silently discards the message in a `catch` block before any sink is ever reached. Don't assume a plain-string trick from one lab carries over to a lab that expects structured data.
- **DOM clobbering needs no `<script>` tags or event handlers to plant itself** — just a nested pair of elements sharing the same `id`/`name`. That's exactly why a sanitizer that only strips "obviously dangerous" markup can still be bypassed: the danger is in what the page's (or a sanitizer library's own) JavaScript does with a global variable it never expected to be overwritable.
- **A sanitizer's own internal config/state can itself be clobbered.** It's not just the target page's variables that are at risk — a third-party sanitizer library (HTMLJanitor, in Lab 7) can have its own filtering logic defeated from the inside if it doesn't defensively guard its own properties against the HTML it's currently sanitizing.

---

[← Back to repo root](../../README.md)
