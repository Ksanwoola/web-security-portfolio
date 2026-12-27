# Lab 1 — File path traversal, simple case

**Level:** Apprentice | **Status:** Solved

## The concept

A huge number of web features read a specific file off the server's disk and serve it back — a product image, an avatar, a report. The lazy (and extremely common) way to build that is to take a filename straight from user input and glue it onto a base directory in code, e.g. `open("/var/www/images/" + filename)`. Operating systems don't care that the developer *meant* for you to stay inside that folder — `../` is a universal "go up one directory" instruction understood by the filesystem itself, so supplying `../../../../etc/passwd` as the filename walks the resolved path up and out of the intended directory entirely.

## The injection point

The shop's product image feature: `GET /image?filename=<name>.jpg`.

## Exploitation

No filtering at all — first attempt worked directly:

```
GET /image?filename=../../../../etc/passwd
```

Came back `200 OK` with the full contents of `/etc/passwd` (`root:x:0:0:root:/root:/bin/bash`, etc.).

## General lesson

The simplest, unfiltered case — no traversal-sequence blocking, no path validation at all. A handful of `../` segments (enough to be certain you've climbed above the actual base directory, however deep it is) followed by the real absolute path is enough. Every later lab in this topic adds one specific, narrow defense against this exact technique — this lab is the baseline to compare them against.

## Real-world context

This bug class isn't just an academy exercise: **CVE-2021-41773**, a path-traversal flaw in Apache HTTP Server 2.4.49 (CVSS 9.8), went from disclosure to active mass exploitation across the internet in under 72 hours, and — because the vulnerable server had `mod_cgi` enabled — escalated from "read an arbitrary file" all the way to full remote code execution. The underlying bug was a subtly broken path-normalization routine, i.e. the exact same "strip/validate traversal sequences, but get the logic subtly wrong" pattern this whole topic's remaining labs walk through deliberately.

---

[All path traversal labs](./README.md) · [Lab 2 →](./lab-02.md)
