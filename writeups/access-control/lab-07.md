# Lab 7 — User ID controlled by request parameter with data leakage in redirect

**Level:** Apprentice | **Status:** Solved

## The concept

This time the access control check actually runs and (correctly) decides you shouldn't see carlos's account — the server responds with a redirect rather than a clean `200 OK`. But the redirect still carries a response *body* underneath the `3xx` status and `Location` header, and that body was already fully rendered — including carlos's account data — before the redirect was tacked on. A browser (or anyone just following the redirect) never sees it, but the data was sent over the wire regardless.

## Exploitation

```
GET /my-account?id=carlos
```

Got a redirect response back, but the raw body (visible in Burp — not something a browser would show you, since it just follows `Location` automatically) still contained the full account page, API key included.

## General lesson

An access control check that decides "don't show this" has to stop the response from containing the sensitive data at all — not just add a redirect on top of a response body that was already built with that data inside it. If the order of operations is "render the full page, then decide to redirect instead," the leak already happened in the HTTP response itself, regardless of what any browser does with the `Location` header afterward. Always inspect raw response bodies in a proxy rather than trusting that "it redirected" means "nothing sensitive came back."

---

[All access control labs](./README.md) · [← Lab 6](./lab-06.md) · [Lab 8 →](./lab-08.md)
