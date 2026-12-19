# Lab 14 — SQL Injection: Blind SQL injection with time delays

**Level:** Practitioner | **Status:** Solved

## Payload

```
'; SELECT CASE WHEN (condition) THEN pg_sleep(10) ELSE pg_sleep(0) END--
```

## Why it worked

With no visible or error-based signal at all, response time becomes the oracle: a ~10-second delay means the condition evaluated true.

## Extra context

**Password recovered:** `fcv8y7ectmiehlft77xn`. See the [cheat sheet](../../notes/sql-injection-cheatsheet.md) for the equivalent delay function on each engine (`SLEEP()`, `WAITFOR DELAY`, etc).

---

[← Lab 13](./lab-13.md) · [All SQL injection labs](./README.md) · [Lab 15 →](./lab-15.md)
