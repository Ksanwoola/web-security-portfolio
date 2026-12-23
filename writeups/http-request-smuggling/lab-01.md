# Lab 1 — HTTP Request Smuggling: Confirming a CL.TE vulnerability via differential responses

**Level:** Practitioner | **Status:** Solved

First lab in the HTTP Request Smuggling topic.

## The setup

A front-end/back-end server pair where the **front-end doesn't support chunked encoding at all**, forcing it to rely purely on `Content-Length` to determine where a request body ends. The back-end **does** support `Transfer-Encoding: chunked`. This mismatch — one server trusting Content-Length, the other trusting chunked framing — is a classic CL.TE setup.

## The concept

Two headers can both claim to describe a request body's length:
- `Content-Length: N` — body is exactly N bytes
- `Transfer-Encoding: chunked` — body is sent as a series of length-prefixed chunks, ending in a zero-length chunk (`0\r\n\r\n`)

If a request sends **both**, and the front-end and back-end each honor a *different* one, they'll disagree about where the request actually ends. Whatever's left over, from the perspective of whichever server stopped reading first, gets treated as the start of the **next** request on that same connection.

## Building the attack

Crafted a request with both headers, and a body consisting of:
1. A terminating zero-length chunk: `0\r\n\r\n`
2. A deliberately incomplete "smuggled" request directly after it: `GET /404xyz HTTP/1.1\r\nFoo: X` (no trailing blank line — left open on purpose)

`Content-Length` was set to the **exact** byte count of that whole body — 33 bytes:
- `0\r\n\r\n` → 5 bytes
- `GET /404xyz HTTP/1.1\r\n` → 22 bytes
- `Foo: X` → 6 bytes

Since the front-end trusts Content-Length, it forwards the complete 33-byte body as-is. The back-end, trusting the chunked encoding, stops reading the instant it hits `0\r\n\r\n` (5 bytes in) — the remaining 28 bytes (`GET /404xyz HTTP/1.1\r\nFoo: X`) are left stranded in the connection, unconsumed by this request.

## Executing it in Burp Repeater

Built this as **two requests in a Repeater tab group**:
1. The CL.TE attack request (POST, both headers, the crafted body) — sent **first**
2. A plain `GET / HTTP/1.1` — sent **second**, over the same TCP connection

Both tabs were switched to **HTTP/1** (the lab supports HTTP/2, but this attack's framing trick only works over HTTP/1), then sent using Burp's **"Send group in sequence (single connection)"** option, which issues grouped requests one after another on a single connection instead of opening a fresh one for each.

The stranded `GET /404xyz HTTP/1.1\r\nFoo: X` text merged directly with the start of the real second request's bytes, mangling the back-end's view of that request line enough that it couldn't be routed correctly. The response to the *second* request came back as a **404 Not Found** instead of the normal homepage — proof the desync worked, since nothing about the second request itself should ever 404 on its own.

## Mistakes and fixes

- **Miscounted the Content-Length on the first attempt** (37 instead of 33) — fixed by breaking the body into pieces and counting each one separately rather than guessing the total at a glance.
- **Burp Repeater kept silently overwriting the deliberately-wrong Content-Length** back to the real length. This is controlled by a setting called "Automatically update Content-Length header when the request is edited" — found and disabled it under **Settings → Tools → Repeater** specifically. Note: there's an identically-named setting under Settings → Tools → **Proxy** that does *not* affect Repeater at all — each Burp tool has its own independent copy of this setting.
- **Sent the grouped tabs in the wrong order** at first (victim request before attack request) — "Send group in sequence" fires tabs left-to-right in the group's tab bar, so the attack tab had to be dragged to the left of the victim tab.

## General lesson

A front-end/back-end pair that resolve `Content-Length` vs. `Transfer-Encoding` differently can be desynced by sending a request with both headers, where the body's true end (per one server's rules) doesn't match where the other server thinks it ends. The core craft skill is exact byte-counting of the smuggled portion — get the Content-Length wrong and the attack either fails cleanly or breaks the connection outright. The Burp-specific gotchas worth remembering: disable each tool's own "auto-fix Content-Length" setting individually, and double-check grouped-request send order, since both are easy to get subtly wrong without any obvious error message pointing at the real cause.

---

[All HTTP request smuggling labs](./README.md)
