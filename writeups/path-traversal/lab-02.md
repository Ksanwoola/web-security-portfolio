# Lab 2 — File path traversal, traversal sequences blocked with absolute path bypass

**Level:** Practitioner | **Status:** Solved

## The twist

The app blocks `../` traversal sequences, but "treats the supplied filename as being relative to a default working directory" — a phrase worth paying attention to. Many languages' path-joining functions (Python's `os.path.join(base, user_input)` and equivalents elsewhere) have a well-known quirk: if `user_input` is itself an **absolute path** (starts with `/`), the function discards the base directory entirely and just returns the absolute path. The traversal-sequence filter has nothing to catch, because the bypass uses no traversal sequences at all.

## Exploitation

```
GET /image?filename=/etc/passwd
```

No dots, no `../` — just the bare absolute path. Solved on the first attempt.

## General lesson

A filter that only blocks `../`-style relative traversal sequences says nothing about absolute paths. If the underlying file-path-joining mechanism silently prefers an absolute path over its own base directory (a common, often-unintentional behavior baked into standard library functions), supplying the target file's full absolute path sidesteps the entire traversal-sequence defense without needing a single traversal character.

---

[All path traversal labs](./README.md) · [← Lab 1](./lab-01.md) · [Lab 3 →](./lab-03.md)

