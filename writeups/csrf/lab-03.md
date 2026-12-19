# Lab 3 — CSRF: CSRF where token validation depends on token being present

**Level:** Practitioner | **Status:** Solved

## The gap

Same `email`/`csrf` POST endpoint as the previous two labs, but this time the method isn't the gap — the server only validates the `csrf` parameter's value **when the parameter is present at all**.

Confirmed in Burp Repeater: took the normal valid POST, deleted the entire `&csrf=...` field from the body (leaving just `email=...`, still as POST) — server still returned a `302` success redirect, proving the check is skipped whenever the parameter is simply omitted, as opposed to present-but-wrong.

## Exploit

Identical to [Lab 1](./lab-01.md)'s undefended form — a bare hidden `<form method="POST">` with only the `email` input, no `csrf` field at all. Omitting the parameter is indistinguishable from "no CSRF protection" as far as this endpoint is concerned.

## Lesson

A CSRF token's presence in the *normal* request isn't proof it's being checked. Always test **removing the token parameter entirely** (not just sending a wrong value) — some validation logic only runs a check *if* the field shows up, skipping it silently otherwise. This is the same bug shape as [Lab 2](./lab-02.md)'s method gap, just applied to a parameter instead of an HTTP verb.

---

[← Lab 2](./lab-02.md) · [All CSRF labs](./README.md) · [Lab 4 →](./lab-04.md)
