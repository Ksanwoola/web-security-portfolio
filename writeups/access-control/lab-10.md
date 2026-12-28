# Lab 10 — URL-based access control can be circumvented

**Level:** Practitioner | **Status:** Solved

## The concept

The admin panel at `/admin` has no authentication of its own, but a front-end component (reverse proxy / load balancer) is configured to block any external request whose literal path is `/admin`. The back-end application framework, however, supports an `X-Original-URL` header, which it uses to decide internal routing *instead of* the actual request path — a legitimate feature meant for things like URL rewriting, but one the front-end's path-based block has no awareness of at all.

The front-end checks the path it sees (`/login`, allowed) and never looks at that header; the back-end trusts the header over the path for routing. Neither side closes the gap the other leaves open.

## Exploitation

First attempt failed with a malformed request (the header value got merged into the request line by mistake). Once structured correctly as a genuine separate header:

```
GET /login HTTP/2
X-Original-URL: /admin/delete?username=carlos
```

— this returned `"Missing parameter 'username'"`, which was the key clue: the backend was reading the *path* from `X-Original-URL` but still reading *query parameters* from the real request line, not from inside that header value. Split them accordingly:

```
GET /login?username=carlos HTTP/2
X-Original-URL: /admin/delete
```

This reached the real admin-delete logic with `carlos` deleted, solving the lab.

## General lesson

Access control enforced at one layer (a reverse proxy matching on literal request paths) is worthless if a different layer underneath it (the application framework) can be told to route based on something else entirely, like a custom header. Front-end and back-end have to agree on exactly what determines a request's destination — if they don't, any header or mechanism the back-end trusts that the front-end doesn't inspect is a bypass waiting to be found. The actual fix is enforcing the access check in the application itself, not relying on infrastructure in front of it to filter by path alone.

---

[All access control labs](./README.md) · [← Lab 9](./lab-09.md) · [Lab 11 →](./lab-11.md)
