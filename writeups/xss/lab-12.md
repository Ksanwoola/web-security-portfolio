# Lab 12 — XSS: Stored DOM XSS

**Level:** Practitioner | **Status:** Solved

## Payload

```
<><img src=1 onerror=alert(1)>
```

## Why it worked

`/resources/js/loadCommentsWithVulnerableEscapeHtml.js`'s `escapeHTML()` did `html.replace('<', '&lt;').replace('>', '&gt;')` — no `g` flag, so only the *first* `<` and first `>` in a string get escaped. Prepending a dummy `<>` pair soaks up that one-time replace, so the real payload passes through untouched.

## Extra context

**Assistant-side lesson from this lab:** the comment field was wrongly assumed to be safely escaping (because an earlier typo'd attempt didn't fire), leading to an unnecessary detour into the Website/`href` field before re-reading the actual filter code and finding the single-replace bug in the field originally tried. Lesson: when a stored field *appears* safe because one payload didn't fire, check the actual filter code before pivoting elsewhere.

---

[← Lab 11](./lab-11.md) · [All XSS labs](./README.md) · [Lab 13 →](./lab-13.md)
