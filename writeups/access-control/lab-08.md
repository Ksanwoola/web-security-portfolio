# Lab 8 — User ID controlled by request parameter with password disclosure

**Level:** Apprentice | **Status:** Solved

## The concept

Same baseline IDOR (`/my-account?id=<user>`, no ownership check) as Lab 5 — but this account page also pre-fills a "change password" form with the user's *existing* password, displayed as a masked input (`type="password"`, shown as dots). Masking is a purely visual/UI behavior of that input type; it doesn't remove or encrypt the actual value sitting in the HTML's `value` attribute — anyone reading the raw response (rather than rendering it in a browser) sees the real password in plaintext.

## Exploitation

```
GET /my-account?id=administrator
```

In the response HTML:

```html
<input required type=password name=password value='y8ptvc7z0h7mh55r4b3a' />
```

Logged out, logged back in as `administrator` using that disclosed password, then used the (now-legitimate) admin session to go to `/admin` and delete `carlos`, solving the lab.

## General lesson

"Masked" in the UI is a presentation detail, not a security control — a masked input still ships its real value to the client in the HTTP response, same as any other field. More broadly: never pre-fill a sensitive credential (password, token, secret) back into a form at all, masked or not. If a user needs to change their password, ask them to enter a *new* one; there's no legitimate reason to echo the current one back to the client in any form, visible or hidden.

---

[All access control labs](./README.md) · [← Lab 7](./lab-07.md) · [Lab 9 →](./lab-09.md)
