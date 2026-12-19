# Lab 5 — SQL Injection: SQL injection UNION attack, retrieving data from other tables

**Level:** Apprentice | **Status:** Solved

## Payload

```
' UNION SELECT username, password FROM users--
```

## Why it worked

With the right column count and a known-text column in hand, a UNION can pull rows from any table the database user can read — not just the table the original query was written to query.

## Extra context

**This is the payoff lab** for the UNION technique: everything before it (column count, text column) was setup for this.

---

[← Lab 4](./lab-04.md) · [All SQL injection labs](./README.md) · [Lab 6 →](./lab-06.md)
