# Lab 1 — OS command injection: Simple case

**Level:** Apprentice | **Status:** Solved

## The injection point

A product page's "Check stock" feature POSTs `productId` and `storeId` to `/product/stock`, and the application executes a shell command containing both values, returning the raw command output directly in the response:

```
productId=1&storeId=1
```
Response:
```
62
```
(a plain stock count — this feature's whole output IS the command's output, so anything extra the shell runs also lands in the response)

## Technique: separator + command

The backend builds something like `stockreport.pl <productId> <storeId>` and hands it to the shell as one string. Appending a separator character and a harmless, verifiable command chains a second command onto the intended one:

```
productId=1&storeId=1;whoami
```

The shell receives `stockreport.pl 1 1;whoami`. The `;` ends the first command and starts a new one — both run, and both outputs get concatenated into the response:

```
62
peter-WBTa1v
```

`peter-WBTa1v` is the Linux user account the web application process runs as on the backend — proof of arbitrary command execution, not just a broken stock checker.

## General lesson

This is the easiest OS command injection case: the response echoes raw command output directly, so confirmation is just reading the response body. Real targets are rarely this generous — most of the rest of this topic is the blind case, where there's no output channel at all and detection has to rely on timing or out-of-band callbacks instead.

---

[All OS command injection labs](./README.md) · [Lab 2 →](./lab-02.md)
