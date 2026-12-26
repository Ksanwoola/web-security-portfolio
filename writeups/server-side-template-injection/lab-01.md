# Lab 1 — Basic server-side template injection

**Level:** Practitioner | **Status:** Solved

## The injection point

The shop's homepage reflects a `message` query parameter directly onto the page (e.g. used to show "Unfortunately this product is out of stock" when a stock check fails):

```
/?message=Unfortunately this product is out of stock
```

The lab description names the engine: **ERB** (Embedded Ruby), Ruby's built-in templating system. In ERB, `<% code %>` runs Ruby with no output, and `<%= code %>` runs Ruby and inserts its return value into the page. If the app builds the template by string-concatenating `message` directly into the ERB source (instead of passing it in as a template variable), an attacker's `<%= %>` block becomes live, arbitrary Ruby.

## Detection

Submitted ERB's own evaluation syntax as the `message` value:

```
<%= 7*7 %>
```

The page rendered `49` instead of echoing the literal text — confirming SSTI, and confirming ERB specifically (matches the lab's own stated engine).

## Exploitation

Goal: delete `morale.txt` from Carlos's home directory. Ruby has a built-in `File.delete(path)` method for exactly this.

**First attempt** (wrong):
```
<%=File.delete(path) %>
```
Result: `Internal Server Error — undefined local variable or method 'path' for main:Object (NameError)`.

The mistake: `path` was typed as a bare, undeclared Ruby identifier — Ruby has no idea what it refers to, since it was never defined as a variable anywhere. `File.delete` needs an actual string literal naming the file.

**Working payload**:
```
<%=File.delete("/home/carlos/morale.txt")%>
```

This evaluated as real Ruby, deleted the file server-side, and solved the lab.

## General lesson

Once `<%= %>` evaluation is confirmed, the block runs genuine Ruby, not a sandboxed expression language — any method call inside it needs real arguments (a quoted string, a number, etc.), exactly like writing normal Ruby anywhere else. A `NameError`/`undefined local variable or method` response is the interpreter telling you precisely that: the token you used isn't a value, it's an unbound name.

---

[All SSTI labs](./README.md) · [Lab 2 →](./lab-02.md)
