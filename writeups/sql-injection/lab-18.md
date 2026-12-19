# Lab 18 — SQL Injection: SQL injection with filter bypass via XML encoding

**Level:** Expert | **Status:** Solved

## Payload

```
1 UNION SELECT username || '~' || password FROM users
```

XML-entity-encoded character-by-character via Burp's Hackvertor extension (dec_entities tag) before sending.

## Why it worked

The WAF pattern-matched SQL keywords in plaintext; XML-entity-encoding each character defeats that keyword match while the database still decodes and executes the real SQL underneath it. Also required recognizing an earlier UNION "failure" as a data-type mismatch (the `quantity` column is text, not numeric) rather than a wrong column count.

## Extra context

**Credentials recovered:** `administrator` / `7603qhntjg2l37x2my2z`. **Lesson for manual WAF-bypass encoding:** use a dedicated tool (Hackvertor) instead of hand-typing XML/HTML entities — hand-encoding is slow and error-prone.

---

[← Lab 17](./lab-17.md) · [All SQL injection labs](./README.md)
