# Lab 12 — SQL Injection: Blind SQL injection with conditional errors

**Level:** Practitioner | **Status:** Solved

## Payload

```
' AND (SELECT CASE WHEN (condition) THEN 1 ELSE 1/0 END)--
```

Run per candidate character, swapping (condition) for the substring comparison being tested.

## Why it worked

A true condition evaluates `1` harmlessly; a false one forces a `1/0` division error — a `500` vs `200` response status becomes the oracle even when there's no visible content difference at all.

## Extra context

**Password recovered:** `19oelwn9hmvu38sy5tz2`.

---

[← Lab 11](./lab-11.md) · [All SQL injection labs](./README.md) · [Lab 13 →](./lab-13.md)
