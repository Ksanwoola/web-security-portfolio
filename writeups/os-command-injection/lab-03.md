# Lab 3 — OS command injection: Blind with output redirection

**Level:** Practitioner | **Status:** Solved

## The injection point

Same feedback form / `email` parameter pattern as Lab 2 — fully blind, no output in the response, execution happens asynchronously. This lab's own description hands over the technique: there's a writable folder at `/var/www/images/`, and the application serves product images straight out of it.

## Technique: redirect output into a served file

Instead of trying to read command output anywhere in the HTTP response, redirect it into a file inside a folder the app already serves statically — then fetch that file via the app's normal image-serving URL.

```
email=kjbdjfb@kfngk.com$(whoami > /var/www/images/output.txt)
```

`$(...)` command substitution again (this app quotes the input, same as Lab 2), running `whoami` and redirecting its output (`>`) into a plain file in the writable, web-accessible folder.

## Mistake caught before it worked

First attempt used a literal placeholder-style filename, `<something>.txt`. Two problems with that: it's an unfilled placeholder, and `<`/`>` are themselves shell metacharacters — using them inside a filename breaks the command into unintended extra redirections. Fixed by using a plain alphanumeric filename (`output.txt`).

## Retrieving the result

Navigated to the app's image-serving URL with the new filename:
```
https://LAB-ID.web-security-academy.net/image?filename=output.txt
```
Response body:
```
peter-UW8auv
```

## General lesson

When output can't be read in the response and setting up out-of-band infrastructure isn't necessary (or a writable served path is simpler), redirecting command output into any folder the app serves statically turns a blind sink into a fully readable one — via a completely separate, unrelated request. It's a nice middle ground between pure timing/OOB proof-of-execution and directly readable output.

---

[All OS command injection labs](./README.md) · [← Lab 2](./lab-02.md) · [Lab 4 →](./lab-04.md)
