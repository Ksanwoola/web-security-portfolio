# Lab 2 — Exploiting HTTP request smuggling to bypass front-end security controls (CL.TE)

**Level:** Practitioner | **Status:** Solved

## The setup

A front-end/back-end pair with a CL.TE mismatch (front-end trusts `Content-Length`, back-end trusts `Transfer-Encoding: chunked`). There's an admin panel at `/admin` that deletes users, but the front-end blocks any direct request to `/admin`. Goal: smuggle a request past the front-end's block, straight to the back-end, that deletes the user `carlos`.

## Why a bare smuggled request wasn't enough

My first attempt just smuggled `GET /admin/delete?username=carlos HTTP/1.1` directly, the same way as a basic CL.TE desync. Sending it (even repeatedly) did nothing — no error, no effect. The reason: the back-end's `/admin` panel only accepts requests whose `Host` header says `localhost` — it treats that as proof the request originated internally rather than from a public front-end-routed request. Without that header, the smuggled request never reaches the admin logic at all.

## Building it up step by step (per the lab's own escalation)

**Attempt 1** — smuggle a bare `GET /admin`: blocked, because it's missing `Host: localhost`.

**Attempt 2** — add `Host: localhost` to the smuggled request:
```
GET /admin HTTP/1.1
Host: localhost
X-Ignore: X
```
Still blocked — but for a *different* reason now: when this gets sent twice in sequence (the standard way to trigger a CL.TE desync reliably), the **second** real request's own `Host` header collides with the smuggled one, and the merged result is rejected.

**Attempt 3 (working)** — instead of letting the second request's `Host` header collide, give the smuggled request its own `Content-Type` and `Content-Length`, with a tiny placeholder body (`x=`), so that the second request's bytes get absorbed as part of the *smuggled request's own body* rather than becoming a second clashing header block:
```
POST / HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded
Content-Length: 139
Transfer-Encoding: chunked

0

GET /admin/delete?username=carlos HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Content-Length: 10

x=
```
`Content-Length: 139` is the exact byte count of everything from the `0` chunk terminator through the trailing `x=` (no final newline — left open on purpose so the next request's bytes complete it).

## Executing it in Burp Repeater

- Captured a real request to the new lab instance via Proxy → HTTP history → "Send to Repeater", so the `Host` header and target were pre-filled correctly.
- Manually switched the tab's protocol to **HTTP/1** via Inspector → Request attributes (the lab supports HTTP/2, but this technique requires HTTP/1 framing).
- Disabled "Update Content-Length" in the tab's Repeater settings first, to stop Burp from silently overwriting the deliberately-engineered length.
- Sent this exact request **twice in sequence on a single connection** (Burp's "Send group (single connection)" option) — not two different requests, the *same* crafted request both times. The first copy's smuggled tail gets completed by the second copy's own bytes.
- The second response came back as **302 Found, Location: /admin** — proof the smuggled request reached the admin panel successfully. Repointing the smuggled URL from `/admin` to `/admin/delete?username=carlos` (keeping everything else identical) completed the deletion and solved the lab.

## Mistakes and fixes

- **First build was missing `Host: localhost` entirely** — found by comparing against the lab's own official solution walkthrough after repeated individual sends produced no effect.
- **Miscounted the body length by 2 bytes on the first attempt** (declared `Content-Length: 49` for an earlier, simpler version of this payload, but the actual body was only 47 bytes — missing the trailing `\r\n` after the smuggled request line). Caught it by selecting the body text in Burp's Raw view and reading the exact byte count off the Inspector panel's "Selection" counter, rather than hand-counting from memory.
- Initially assumed this lab's technique only needed *repeated individual sends* (unlike the earlier TE.CL confirming lab, which explicitly requires two requests over one connection) — that assumption was wrong. This lab **also** needs the "send twice, same connection" technique; the difference from the TE.CL lab is in what the smuggled payload itself needs to contain (the `Host: localhost` + self-contained Content-Length trick), not in how it's delivered.

## General lesson

A desync vulnerability doesn't automatically hand you an exploit — the smuggled request still has to satisfy whatever the back-end actually checks (here, a `Host: localhost` self-trust check). When the second real request's own headers would collide with something in the smuggled request, give the smuggled request its own `Content-Length` and a short body so the colliding bytes get swallowed as *body content* instead of competing header lines. Byte-counting mistakes are easy to make by hand on longer payloads — use the tool's own selection/byte-count feature to verify rather than mentally re-adding numbers.

---

[All HTTP request smuggling labs](./README.md)
