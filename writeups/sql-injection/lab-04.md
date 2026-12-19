# Lab 4 — SQL Injection: SQL injection UNION attack, finding a column containing text

**Level:** Apprentice | **Status:** Solved

## Payload

```
' UNION SELECT 'a',NULL,NULL--
```

Cycling which position holds 'a' until one reflects into the page with no error.

## Why it worked

Non-text (e.g. integer) columns error on a string literal — whichever position *doesn't* error, and actually reflects `'a'` into the rendered page, is a text column you can use to exfiltrate data in later labs.

## Extra context

**Step 2 of a UNION attack** — not every column that accepts a string also *displays* it; you need the one that's both type-compatible and visibly reflected.

---

[← Lab 3](./lab-03.md) · [All SQL injection labs](./README.md) · [Lab 5 →](./lab-05.md)
