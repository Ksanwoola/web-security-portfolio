# Lab 21 — XSS: Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped

**Level:** Practitioner | **Status:** Solved

## Payload

```
${alert(1)}
```

## Why it worked

New sink type: a JS **template literal** (backtick-delimited string). Every obvious special character was locked down — angle brackets, both quote types, backslash, even the backtick itself. None of it mattered: template literals support `${...}` substitution syntax, which evaluates whatever's inside as live JavaScript without ever breaking out of or closing the surrounding backtick string — directly analogous to the AngularJS `{{ }}` sink.

---

[← Lab 20](./lab-20.md) · [All XSS labs](./README.md) · [Lab 22 →](./lab-22.md)
