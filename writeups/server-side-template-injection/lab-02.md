# Lab 2 — Basic server-side template injection (code context)

**Level:** Practitioner | **Status:** Solved

## The injection point

`/my-account`'s "Preferred name" dropdown POSTs to `/my-account/change-blog-post-author-display`:

```
blog-post-author-display=user.first_name&csrf=...
```

The dropdown's real options are bare Python-style expressions with **no braces at all** (`user.first_name`, `user.last_name`, etc.) — a strong signal this is "code context": the value is spliced directly into the template *source*, not passed in as ordinary template data. Since the dropdown only offers a few fixed options, arbitrary values had to be submitted by intercepting and editing the request in Burp.

The preference renders as part of a blog post's comment **author byline**.

## Detection

Set the value to `{{7*7}}` via Burp, then checked a blog post's comments (`/post?postId=10`) — the byline showed `49` instead of literal text, confirming SSTI via `{{ }}` syntax (Tornado, per the lab description).

## Working out the wrapping (the real puzzle in this lab)

A first combined payload, `{% import os %}{{os.system('whoami')}}`, produced:

```
Internal Server Error
... _tt_tmp = % import os %} {{os.system('whoami') # ...
SyntaxError: invalid syntax
```

The generated code's `_tt_tmp = ` line — Tornado's own boilerplate for a `{{ expression }}` — never showed a leading `{{` around the submitted value. A second test (submitting the legitimate baseline `user.first_name` with stray extra text appended) showed the exact same pattern. This proved the application **already wraps whatever you submit in its own `{{` / `}}`** — the real template is effectively `{{<blog-post-author-display value>}}`. Submitting a payload that starts with its own `{{`/`{%` just nests inside the app's already-open brace, breaking the Python parse.

## Fix

Since the app supplies the opening `{{` and the trailing `}}` itself, the submitted value must:
1. Immediately **close** that implicit expression
2. Add fresh, self-contained template directives of its own
3. Leave the very last one **unclosed** — the app's own trailing `}}` closes it

```
1}}{% import os %}{{os.system('whoami')
```

Once wrapped by the app this becomes:

```
{{1}}{% import os %}{{os.system('whoami')}}
```

Three valid Tornado directives in a row: a harmless `1` (closes the implicit open brace without an empty/invalid expression), the `os` import, then the live `os.system()` call.

## Exploitation

Confirmed first with `whoami` — the byline rendered `carlos 10`: `1` (the placeholder) directly concatenated with `0` (the exit code `os.system()` returns on success), proving genuine command execution with no space between the two evaluated expressions.

Swapped the command for the real goal:

```
1}}{% import os %}{{os.system('rm /home/carlos/morale.txt')
```

This deleted the file and solved the lab.

## General lesson

"Code context" SSTI doesn't always mean your input becomes the *entire* template source — it can land inside delimiters the application already provides around it. When a detection probe written as a complete `{{ }}`/`{% %}` block throws a syntax error that traces back to a missing opening delimiter in the generated code, suspect the app is wrapping your raw value in its own fixed `{{ }}`. Test this by submitting a bare, brace-free value mirroring the application's own legitimate option values (if visible, e.g. a dropdown's real parameter), then build your payload to close-and-reopen around that wrapping rather than assuming you own the whole template.

---

[All SSTI labs](./README.md) · [← Lab 1](./lab-01.md) · [Lab 3 →](./lab-03.md)
