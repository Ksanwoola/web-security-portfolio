# Lab 18 — XSS: Reflected XSS into a JavaScript string with single quote and backslash escaped

**Level:** Practitioner | **Status:** Solved

## Payload

```
</script><script>alert(1)</script>
```

## Why it worked

Same `var searchTerms = 'INPUT';` sink as Lab 9, but this filter escapes both the single quote AND the backslash — sending `\'` (trying to cancel the filter's own escaping) came back as `\\\'`, confirming a naive per-character filter rather than sequence-aware parsing. Neither trick works. But the filter never touches angle brackets, and the HTML parser looks for a literal `</script>` as plain text *before* the JS parser ever evaluates what's inside — so closing the script tag early and opening a fresh one sails past the quote/backslash escaping entirely.

---

[← Lab 17](./lab-17.md) · [All XSS labs](./README.md) · [Lab 19 →](./lab-19.md)
