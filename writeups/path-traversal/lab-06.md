# Lab 6 — File path traversal, validation of file extension with null byte bypass

**Level:** Practitioner | **Status:** Solved

## The twist

The app validates that the supplied filename **ends with** the expected extension (`.jpg`), to make sure users can only ever request image files. The check looks at the whole string you send — but the underlying file-opening call sits on top of older, C-based filesystem APIs where a **null byte** (`\0`) means "end of string."

Put a null byte in the middle of the value and the two layers disagree about where the string stops: the extension-validation code reads the entire string (seeing a valid `.jpg` at the very end, so it passes), while the actual file-open call reads only up to the null byte and ignores everything after it.

## Exploitation

```
GET /image?filename=../../../etc/passwd%00.jpg
```

`%00` is the URL-encoded null byte. The validator sees `...etc/passwd%00.jpg`, which does end in `.jpg` — check passed. The file-open call underneath stops at the null byte and actually opens `../../../etc/passwd`, ignoring the fake `.jpg` suffix entirely. Solved on the first attempt, full `/etc/passwd` returned.

## General lesson

Any time two different layers of a system parse the same string, a byte that means something special to only one of them (here, a C-string terminator) is a classic injection point — the two layers end up disagreeing about where the "real" string ends. A suffix/extension check validates the string as the validator sees it; it says nothing about what the component actually consuming that string will do with it.

---

**Path Traversal topic complete — 6/6 labs solved.**

[All path traversal labs](./README.md) · [← Lab 5](./lab-05.md)
