# Lab 25 — XSS: Reflected XSS with AngularJS sandbox escape without strings

**Level:** Expert | **Status:** Solved

## Payload

```
search=1&toString().constructor.prototype.charAt%3d[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,49,125,32,125,32,125,59,97,108,101,114,116,40,49,41,47,47)=1
```

## Why it worked

A well-known, research-grade AngularJS sandbox bypass (originally published by PortSwigger's Gareth Heyes). The lab removes `$eval` and blocks typing any quote character at all, so no string literal can be written directly. `toString()` manufactures a real string with zero quotes typed; `.constructor.prototype` reaches `String.prototype`; overwriting its `.charAt` method with `[].join` silently corrupts AngularJS's internal sandbox validation (which calls `.charAt()` on strings to check expressions are "safe") — once that call does something else, the check stops working for every string on the page. From there, `orderBy`'s sort-predicate argument is built via `fromCharCode(...)`, converting plain numbers into the literal text `x=1} } };alert(1)//` with no characters typed directly.

## Extra context

Treated as a "read the official solution, then understand the mechanism deeply" lab — this is a specific piece of external security research, not something derivable through normal trial and error.

---

[← Lab 24](./lab-24.md) · [All XSS labs](./README.md) · [Lab 26 →](./lab-26.md)
