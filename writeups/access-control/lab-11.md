# Lab 11 — Method-based access control can be circumvented

**Level:** Practitioner | **Status:** Solved

## The concept

Access control here is enforced per-HTTP-method rather than per-endpoint consistently. Viewing the admin panel (`GET /admin`) correctly checks that the session belongs to an administrator. But the actual state-changing action behind it — `POST /admin-roles`, which upgrades or downgrades a user's role — only checks that *someone* is logged in, not that they're an admin. The role check exists on the page that displays the controls, but not on the endpoint those controls actually submit to.

## Finding the gap

Logged in as `administrator:admin` first to observe the legitimate flow, capturing the real request format:

```
POST /admin-roles
username=wiener&action=upgrade
```

→ `302 Found`, redirected to `/admin`.

## Exploitation

Logged in as `wiener:peter` (a normal, non-admin user) and sent the exact same request with wiener's own session:

```
POST /admin-roles
username=wiener&action=upgrade
```

Accepted — `302 Found`, same as the legitimate admin flow. Following the redirect confirmed `wiener` was now listed with the `ADMIN` role in the panel's user dropdown. A non-admin account used an admin-only action to promote *itself*, with nothing on the backend checking that the caller had permission to invoke it.

## General lesson

Access control can't be attached only to the page/view that happens to expose a sensitive action in the UI — it has to be enforced on the actual endpoint that performs the action, regardless of which HTTP method reaches it or how a legitimate user would normally arrive there. If `GET /admin` is checked but `POST /admin-roles` isn't, the check is cosmetic: anyone who can guess or discover the action endpoint directly bypasses it entirely, method and all.

---

[All access control labs](./README.md) · [← Lab 10](./lab-10.md) · [Lab 12 →](./lab-12.md)
