# Lab 5 — File path traversal, validation of start of path

**Level:** Practitioner | **Status:** Solved

## The twist

This app takes the **full path** as the parameter (not just a filename), e.g. `filename=/var/www/images/53.jpg`, and validates that the supplied value **starts with** the expected folder (`/var/www/images/`). The check only looks at the beginning of the string — it says nothing about what comes after it.

## Exploitation

```
GET /image?filename=/var/www/images/../../../etc/passwd
```

The string literally starts with `/var/www/images/`, so it sails through the `startsWith()`-style check. But the path is still resolved as a whole afterward, and the `../../../` right after the validated prefix climbs straight back out of that folder and over to `/etc/passwd`. First attempt failed because the traversal sequence was left out entirely (`/var/www/images/etc/passwd` — a literal, nonexistent path); adding the `../../../` in between the validated prefix and the target solved it.

## General lesson

A "starts with" / prefix check on a path is a weak defense by itself — it constrains the beginning of the string, not where the path actually ends up resolving to on disk. Anywhere a path is validated by its prefix but then handed whole to a filesystem API that resolves `../` sequences, an attacker can satisfy the check and still escape, just by appending traversal after the required prefix instead of replacing it.

---

[All path traversal labs](./README.md) · [← Lab 4](./lab-04.md) · [Lab 6 →](./lab-06.md)
