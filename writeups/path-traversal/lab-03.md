# Lab 3 — File path traversal, traversal sequences stripped non-recursively

**Level:** Practitioner | **Status:** Solved

## The twist

The app strips `../` from the filename before using it — but only in a single pass, never re-scanning the result afterward. If the stripped sequence is *nested* inside extra junk characters, removing the inner `../` once can leave a fresh `../` behind, assembled from what's left over on either side.

## Exploitation

```
GET /image?filename=....//....//....//....//etc/passwd
```

Each `....//` segment has a `../` sitting inside it (surrounded by an extra `.` and `/`); stripping that inner occurrence once leaves `../` behind, reconstructed from the leftover characters. Repeating the segment enough times to climb past the base directory, then the real path, solved the lab on the first attempt.

## General lesson

A single-pass string replacement is not the same as a recursive/iterative one. Any filter built as `input.replace("../", "")` (no loop, no re-check after the replace) can be defeated by nesting the blocked sequence inside itself — the same fundamental bug shape as the non-global `.replace()` XSS filter bypass from much earlier in this project (`<><img src=1 onerror=alert(1)>`), just applied to path traversal instead of HTML tags. Whenever a filter removes a pattern, ask whether it removes *all* occurrences, *repeatedly*, or just once.

---

[All path traversal labs](./README.md) · [← Lab 2](./lab-02.md) · [Lab 4 →](./lab-04.md)

