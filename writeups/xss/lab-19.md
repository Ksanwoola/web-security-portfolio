# Lab 19 — XSS: Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped

**Level:** Practitioner | **Status:** Solved

## Payload

```
\'-alert(1)//
```

## Why it worked

Same sink family again, but this filter only backslash-escapes the single quote — backslashes the attacker supplies are left completely untouched. Sending a leading backslash before the quote (`\'`) means the filter's own escaping still fires on the quote, combining with the attacker's leading backslash into a complete `\\` sequence (one literal backslash) in the output — leaving the real quote right after it unescaped and able to close the string.

## Extra context

Confirmed the mechanism in Burp Repeater first (checking for `\\'` in the raw response) before building the final payload: backslash+quote closes the string, `-alert(1)` is live JS, `//` comments out the leftover template code.

---

[← Lab 18](./lab-18.md) · [All XSS labs](./README.md) · [Lab 20 →](./lab-20.md)
