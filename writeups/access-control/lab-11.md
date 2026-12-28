# Lab 11: Method-based access control can be circumvented

**Difficulty:** Practitioner
**Category:** Access control vulnerabilities

## Concept

This lab's admin panel enforces access control partly based on the HTTP method of the request. A privileged action (`POST /admin-roles`) correctly checks the caller's role and rejects non-admins — but the same endpoint, when hit with a different HTTP method, skips that check entirely. The backend treats the method as part of *routing*, not as something that changes what access control applies.

## Finding the leak

Logged in as `administrator:admin` and used the admin panel to promote `carlos`, capturing the resulting request in Burp Repeater:

```
POST /admin-roles HTTP/2
Cookie: session=<administrator's session>

username=carlos&action=upgrade
```

This returned `302 Found` — expected, since it was sent as the admin.

To test the actual control, the same request needs to be replayed with a genuinely logged-in `wiener` session (not the admin's). One early mistake here: pulling a cookie that had already expired/rotated out gave misleading "Unauthorized" results that looked like access control working correctly on every method tried — the fix was re-logging into a private window as `wiener:peter`, loading `/my-account` to confirm `200 OK` (not a redirect to `/login`), and taking that *fresh* cookie.

With a confirmed-live `wiener` session:

```
POST /admin-roles HTTP/2
Cookie: session=<wiener's fresh session>

username=carlos&action=upgrade
```
→ `401 Unauthorized` — the POST route is properly access-controlled for non-admins.

## Exploitation

Converted the same request to a `GET` (right-click → Change request method in Burp), which folds the body into the query string, and changed the target user to `wiener`:

```
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Cookie: session=<wiener's fresh session>
```

This succeeded — the role-check that correctly blocked the `POST` version was never applied to `GET` requests on the same endpoint. `wiener` was promoted to admin, solving the lab.

## General lesson

Access control tied to one dimension of a request (the HTTP method, a header, a URL path) rather than to the authenticated user's actual permissions is only as strong as that one dimension is consistently enforced across every route that leads to the same action. If an endpoint can be reached by more than one method, every method needs the same check — checking "is this a POST?" instead of "is this user an admin?" leaves exactly the kind of gap this lab demonstrates. Also worth remembering operationally: always confirm a session cookie is *currently* valid (a `200` on a known-authenticated page, not a redirect to login) before trusting test results built on it — a stale/expired cookie can produce "access denied" responses that look like the control is working when it's actually just an invalid session being rejected.

---

[All access control labs](./README.md) · [← Lab 10](./lab-10.md) · [Lab 12 →](./lab-12.md)
