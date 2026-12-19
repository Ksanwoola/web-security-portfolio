# Tools

Reusable PoC scripts and HTML templates built while solving the labs in [`writeups/`](../writeups). Each is meant to be copied and adapted — swap in a target domain, a payload, or a few measured coordinates rather than writing from scratch.

| File | Use for |
|---|---|
| [`csrf-auto-submit-form.html`](./csrf-auto-submit-form.html) | Any CSRF lab needing a hidden form that submits itself on page load (GET or POST) |
| [`csrf-header-injection-cookie-plant.html`](./csrf-header-injection-cookie-plant.html) | CSRF defenses based on a secondary (non-session) cookie, where a CRLF/header-injection bug lets you plant a matching cookie value |
| [`cswsh-poc.js`](./cswsh-poc.js) | Cross-site WebSocket hijacking — exfiltrate WebSocket traffic to Burp Collaborator |
| [`clickjacking-overlay-template.html`](./clickjacking-overlay-template.html) | The basic invisible-iframe-over-decoy-div clickjacking overlay |
| [`clickjacking-frame-buster-bypass.html`](./clickjacking-frame-buster-bypass.html) | Same overlay, plus the `sandbox="allow-forms"` frame-buster bypass |
| [`clickjacking-multistep.html`](./clickjacking-multistep.html) | Two-decoy overlay for actions that need two sequential clicks across a page navigation |
| [`xss-payload-snippets.md`](./xss-payload-snippets.md) | Quick-copy XSS payloads for common sink types |
