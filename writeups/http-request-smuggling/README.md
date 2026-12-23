# HTTP Request Smuggling

**Status: In progress — 1 lab solved**

HTTP request smuggling exploits a disagreement between a front-end server (load balancer, proxy, CDN) and a back-end server about where one HTTP request ends and the next begins. Both servers read the exact same stream of bytes but can be tricked into drawing that boundary in different places — the leftover bytes one server considers "still part of this request" get treated by the other as the start of the *next* request, letting an attacker smuggle data into a request someone else sends afterward.

The two competing length-signalling headers are `Content-Length` and `Transfer-Encoding: chunked`. When a request carries both, and the front-end and back-end each trust a different one, you get a desync — classified as **CL.TE**, **TE.CL**, or **TE.TE** depending on which server trusts which header.

## Labs

1. [HTTP request smuggling, confirming a CL.TE vulnerability via differential responses](./lab-01.md) — Practitioner

## Cross-cutting lessons

- Getting the `Content-Length` of a smuggling payload exactly right is the core craft skill — count the body byte-by-byte (remembering every line ending is `\r\n`, 2 bytes) rather than guessing.
- Burp Repeater's "Automatically update Content-Length header when the request is edited" setting must be disabled before building these payloads, or Burp silently overwrites the deliberately-wrong value on send. This setting is per-tool (Proxy and Repeater each have their own independent copy) — disabling it in one place does not disable it elsewhere.
- When sending two requests as a group over a single connection (to simulate your attack landing right before a victim's real request), send order matters and isn't automatic — it follows the left-to-right order of tabs in the group.

---

[← SSRF labs](../ssrf/README.md)
