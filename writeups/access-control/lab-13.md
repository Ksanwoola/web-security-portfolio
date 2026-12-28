# Lab 13: Referer-based access control

**Difficulty:** Practitioner
**Category:** Access control vulnerabilities

## Concept

This lab's admin panel restricts access to admin functionality based on the `Referer` request header — effectively asking "did this request come from a page that only an admin would have loaded?" instead of checking the authenticated user's actual role. The `Referer` header is entirely client-controlled: a browser sets it automatically based on navigation, but anything sending requests directly (a proxy, a script) can set it to whatever value it wants.

## Finding the leak

Logged in as `administrator:admin`, performed a role change through the admin panel, and captured the request in Burp:

```
GET /admin-roles?username=wiener&action=downgrade HTTP/2
Cookie: session=<administrator's session>
Referer: https://<lab-id>.web-security-academy.net/admin
```
Response: `302 Found` — succeeded, as expected for the admin.

## Exploitation

Logged into a private window as `wiener:peter`, confirmed the session was genuinely live via `/my-account` (`200 OK`, not a redirect), then sent the same request shape with:
- `username=wiener&action=upgrade` (promoting self instead of acting on carlos)
- wiener's own (non-admin) session cookie
- the `Referer` header **left unchanged**, still claiming `https://.../admin`

```
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Cookie: session=<wiener's fresh session>
Referer: https://<lab-id>.web-security-academy.net/admin
```

This succeeded with `302 Found`, promoting `wiener` to administrator. The server never checked whether the *authenticated session* belonged to an admin — it only checked whether the `Referer` header pointed at the admin panel, a value supplied entirely by the client and trivial to forge on any request sent outside a real browser navigation flow (Burp Repeater, curl, a script).

## General lesson

The `Referer` header (like any other client-supplied header — cookies with unvalidated fields, `X-Original-URL`, custom routing headers seen in earlier labs in this topic) describes where a request *claims* to have come from, not who is making it or what they're authorized to do. Using it as an access control signal conflates "this request happened to arrive via a particular navigation path in a browser" with "this user has the required privilege" — and the former is something an attacker fully controls the moment they're not relying on an actual browser to generate the request. The only trustworthy signal for access control is the authenticated session itself, checked server-side against the actual resource being requested, every time.

---

[All access control labs](./README.md) · [← Lab 12](./lab-12.md)

**Access Control Vulnerabilities topic: complete — 13/13 labs solved.**
