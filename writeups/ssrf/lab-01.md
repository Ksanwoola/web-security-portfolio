# Lab 1 — SSRF: Basic SSRF against the local server

**Level:** Apprentice | **Status:** Solved

## The injection point

A "Check stock" feature takes a full URL as a parameter and fetches it server-side:
```
stockApi=http://stock.weliketoshop.net:8080/product/stock/check?productId=1&storeId=1
```
Whatever URL this value holds, the server goes and fetches it on the attacker's behalf.

## Technique: point it at localhost

Simply replace the URL value with an internal-only address the attacker couldn't normally reach directly:

```
stockApi=http://localhost/admin
```

The server trusts requests coming from `localhost`, so it fetches and returns the admin interface in the response — something that would normally be firewalled off from the public internet entirely.

That interface itself revealed a user-management page listing a "Delete" link per user:
```html
<a href="/admin/delete?username=carlos">Delete</a>
```

Feeding that exact path through the same `stockApi` parameter caused the server to execute the deletion:
```
stockApi=http://localhost/admin/delete?username=carlos
```

## General lesson

This is the simplest form of SSRF: a feature that fetches a user-supplied URL server-side can be pointed at `localhost`/internal addresses to reach interfaces (like admin panels) that are normally only accessible from the server itself, bypassing network-level access restrictions entirely. Once inside, look for further actions exposed by that internal interface (like a delete link) and chain them through the same SSRF parameter.

---

[All SSRF labs](./README.md) · [Lab 2 →](./lab-02.md)

