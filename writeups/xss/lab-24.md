# Lab 24 — XSS: Exploiting XSS to bypass CSRF defenses

**Level:** Practitioner | **Status:** Solved

## Payload

```
XMLHttpRequest GET /my-account -> regex out the live csrf token -> XMLHttpRequest POST /my-account/change-email with that token and a new email
```

## Why it worked

Stored XSS in the blog comment field again, this time defeating a CSRF-protected endpoint rather than stealing data directly. The injected script runs *as* the victim in their own origin, so both requests automatically carry the victim's session cookies — the email gets changed without the attacker ever needing to see or guess the CSRF token in advance, because that's exactly the capability CSRF tokens assume an attacker doesn't have.

## Extra context

Payload adapted directly from PortSwigger's own XSS cheat sheet, swapping in a fresh unique email address per the lab's hint that an already-registered email can't be reused.

---

[← Lab 23](./lab-23.md) · [All XSS labs](./README.md) · [Lab 25 →](./lab-25.md)
