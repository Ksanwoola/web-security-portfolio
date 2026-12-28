# Lab 1 — Unprotected admin functionality

**Level:** Apprentice | **Status:** Solved

## The concept

The admin panel exists, does exactly what you'd expect an admin panel to do, and has no access control check protecting it at all. The only thing "guarding" it is that it isn't linked anywhere visible in the UI — which isn't a defense, just an inconvenience for an attacker, since nothing stops anyone who finds the URL from using it directly.

## Finding the hidden path

A quick look through the homepage's page source for the literal word "admin" only turned up the lab's own title/header text and a link back to the PortSwigger write-up — nothing useful. The actual leak was in `/robots.txt`:

```
User-agent: *
Disallow: /administrator-panel
```

Sites use `robots.txt` to tell search engine crawlers which paths *not* to index — but that file is public, so disallowing a path there just announces its existence to anyone who checks. Trying to hide a URL from search engines is not the same thing as restricting access to it.

## Exploitation

Navigated directly to `/administrator-panel` — loaded immediately with full admin functionality, no login or role check of any kind. Used it to delete the user `carlos`, solving the lab.

## General lesson

An unlinked or "guessable-but-not-linked" URL provides zero actual security — it's obscurity, not access control. The server has to independently verify (on every request to that path) that the current session actually belongs to a user with the admin role; if it doesn't, finding the URL is the entire attack. Checking `robots.txt`, sitemap files, JS bundles, and other places that enumerate paths is a standard first move precisely because this mistake is so common.

---

[All access control labs](./README.md) · [Lab 2 →](./lab-02.md)

