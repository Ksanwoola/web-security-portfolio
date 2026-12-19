# Lab 2 — SQL Injection: SQL injection vulnerability allowing login bypass

**Level:** Apprentice | **Status:** Solved

## Payload

```
administrator'--
```

Submitted as the username; the password field can be anything.

## Why it worked

The trailing `--` comments out the rest of the query, including the `AND password = '...'` check — the password is never actually compared.

## Extra context

**Lesson:** a comment character placed right after your own closing quote is often enough on its own, before you even need a full UNION attack.

---

[← Lab 1](./lab-01.md) · [All SQL injection labs](./README.md) · [Lab 3 →](./lab-03.md)
