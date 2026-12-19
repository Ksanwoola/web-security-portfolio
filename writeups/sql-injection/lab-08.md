# Lab 8 — SQL Injection: SQL injection attack, querying the database type and version on MySQL and Microsoft

**Level:** Practitioner | **Status:** Solved

## Payload

```
' UNION SELECT @@version, NULL--
```

## Why it worked

MySQL and MSSQL both expose version info through the `@@version` global variable — no `FROM` clause required, unlike Oracle.

## Extra context

**Recognizing the engine from syntax alone** is half the battle before you know which cheat-sheet column to use for everything that follows.

---

[← Lab 7](./lab-07.md) · [All SQL injection labs](./README.md) · [Lab 9 →](./lab-09.md)
