# Lab 15 — SQL Injection: Blind SQL injection with time delays and information retrieval

**Level:** Practitioner | **Status:** Solved

## Payload

```
Same time-delay oracle as Lab 14, conditioned on SUBSTRING(password,n,1) = 'c' for each position/candidate character
```

## Why it worked

Extracts the *actual value* (not just true/false) purely from response timing, binary-searching through candidate characters one position at a time.

## Extra context

**Password recovered:** `pys9dilh1z4gdmp2e028`.

---

[← Lab 14](./lab-14.md) · [All SQL injection labs](./README.md) · [Lab 16 →](./lab-16.md)
