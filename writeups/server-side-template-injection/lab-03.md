# Lab 3 — Server-side template injection using documentation

**Level:** Practitioner | **Status:** Solved

## The twist

Unlike the first two labs, the engine isn't named anywhere — identifying it is part of the challenge. Logged in as `content-manager:C0nt3ntM4n4g3r`.

## The injection point

A "Template" textarea at `/product/template?productId=1` — a content-manager feature for editing a product's marketing copy, with Preview/Save buttons. Whatever is typed there feeds straight into the template engine on Preview.

## Fingerprinting

1. `{{7*7}}` → rendered as **literal, unescaped text** — ruled out Jinja2/Twig-style engines.
2. `${7*7}` → evaluated to `49` — confirmed SSTI via the `${...}` family.
3. A deliberately malformed expression, `${7*'7'}` (multiplying a number by a string), produced **no visible output or error at all** — a dead end for fingerprinting via error text this time. Not every probe gives a useful signal; that's fine, move to a different approach.
4. `${.now}` → rendered the current date/time (e.g. `Dec 26, 2026, 8:49:13 PM`). `.now` is a **FreeMarker-specific** built-in — other `${...}`-syntax engines (Velocity, etc.) don't have it. This confirmed the engine: **Apache FreeMarker**.

## Finding the gadget via documentation

FreeMarker templates support a `?new` built-in that instantiates an arbitrary Java class by name and invokes it. FreeMarker's own library ships a utility class built for exactly this purpose: `freemarker.template.utility.Execute`, which runs an OS command and returns its output.

```
${"freemarker.template.utility.Execute"?new()("<command>")}
```

## Mistake caught along the way

First attempt left the literal placeholder text `<your OS command here>` in the payload instead of substituting a real command. The resulting error —

```
Cannot run program "<your": error=2, No such file or directory
```

— actually *confirmed* the gadget worked: the engine genuinely tried to execute a program literally named `<your`, meaning parsing and invocation both succeeded; only the argument was garbage.

## Exploitation

```
${"freemarker.template.utility.Execute"?new()("rm /home/carlos/morale.txt")}
```

Deleted the file and solved the lab.

## General lesson

When a lab doesn't name the engine, fingerprint in two stages:
1. A generic syntax probe (`{{ }}` vs `${ }`) to find the right *family*.
2. An engine-specific **built-in** (not just more math) to nail down the *exact* engine within that family — several engines can share the same bracket syntax.

A deliberately malformed expression that produces no visible error doesn't mean the probe failed — some engines don't surface certain errors to the response at all. Fall back to a positive-identification built-in instead of insisting on an error message.

Once the specific engine is known, its own official documentation is the fastest way to find a built-in "instantiate/call anything" primitive (here, `?new`) and a convenient pre-existing utility class built for exactly this purpose — faster than trying to derive a gadget from general JVM knowledge.

---

[All SSTI labs](./README.md) · [← Lab 2](./lab-02.md) · [Lab 4 →](./lab-04.md)
