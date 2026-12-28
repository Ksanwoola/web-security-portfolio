# Lab 3 — User role controlled by request parameter

**Level:** Apprentice | **Status:** Solved

## The concept

The admin panel at `/admin` exists and is "protected" — but the check behind that protection is a plain, client-supplied cookie: `Admin=false`. The server reads this cookie and trusts it outright rather than looking up the logged-in user's actual role from session data on the backend. Any value the client can set is a value the client can forge.

## Exploitation

Logged in as `wiener:peter` and inspected the request cookies, finding exactly that:

```
Cookie: session=...; Admin=false
```

Changed it to `Admin=true` and re-sent a request to `/admin` — full admin panel loaded, `200 OK`. From there, sent:

```
GET /admin/delete?username=carlos HTTP/2
Cookie: session=...; Admin=true
```

`302 Found`, redirected back to `/admin` — user deleted, lab solved.

## General lesson

Role/permission state must live server-side, tied to the authenticated session, and be looked up fresh on every request — never accepted as a value the client hands back to the server (a cookie, a hidden form field, a request parameter). If a client can set it, a client can set it to whatever they want; "Admin=false" is only one edit away from "Admin=true" with nothing to stop it.

---

[All access control labs](./README.md) · [← Lab 2](./lab-02.md) · [Lab 4 →](./lab-04.md)
