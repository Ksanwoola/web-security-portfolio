# Lab 16 — SQL Injection: Blind SQL injection with out-of-band interaction

**Level:** Practitioner | **Status:** Solved

## Payload

```
An Oracle XXE-style subquery forcing a DNS lookup to a Burp Collaborator domain
```

## Why it worked

When there's no visible, error-based, or timing signal at all, force the database itself to make an outbound network request you can observe independently — confirmed working with a fresh Collaborator payload per attempt.

---

[← Lab 15](./lab-15.md) · [All SQL injection labs](./README.md) · [Lab 17 →](./lab-17.md)
