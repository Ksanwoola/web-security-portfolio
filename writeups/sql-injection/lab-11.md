# Lab 11 — SQL Injection: Blind SQL injection with conditional responses

**Level:** Practitioner | **Status:** Solved

## Payload

```
Cookie: TrackingId=x' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='g
```

Iterated character by character, position by position, through the password.

## Why it worked

A true condition made "Welcome back" appear on the page; a false one made it disappear — the *visible difference itself* is the oracle. No data is ever displayed directly; you only ever learn true/false per guess.

## Extra context

**Password recovered:** `gxnfp9622e8h7jehgx03`. **Core lesson:** sanity-check the oracle with an obviously-true and obviously-false condition first, before trusting it for real extraction.

---

[← Lab 10](./lab-10.md) · [All SQL injection labs](./README.md) · [Lab 12 →](./lab-12.md)
