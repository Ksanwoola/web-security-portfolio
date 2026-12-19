# Lab 6 — SQL Injection: SQL injection UNION attack, retrieving multiple values in a single column

**Level:** Apprentice | **Status:** Solved

## Payload

```
' UNION SELECT NULL, username || '~' || password FROM users--
```

## Why it worked

When only *one* column in the query actually reflects into the response, concatenating two values together with a separator still gets both fields out in a single response row — just split on the separator afterward.

## Extra context

`||` is Oracle/PostgreSQL string concatenation; use `CONCAT()` on MySQL or `+` on MSSQL (see the [SQL cheat sheet](../../notes/sql-injection-cheatsheet.md)).

---

[← Lab 5](./lab-05.md) · [All SQL injection labs](./README.md) · [Lab 7 →](./lab-07.md)
