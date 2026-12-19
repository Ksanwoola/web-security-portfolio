# Lab 1 — SQL Injection: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

**Level:** Apprentice | **Status:** Solved

## Payload

```
' OR 1=1--
```

Submitted in the filter/category parameter.

## Why it worked

The injected `OR 1=1` condition is always true, so the `WHERE` clause stops filtering at all — every row (including hidden/unreleased items) comes back.

## Extra context

**Family:** basic injection, no UNION needed. This is usually the very first SQLi lab anyone solves — the point is seeing that a parameter you assumed was just a filter is actually concatenated straight into a SQL query.

---

[All SQL injection labs](./README.md) · [Lab 2 →](./lab-02.md)
