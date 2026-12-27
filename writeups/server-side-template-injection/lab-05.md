# Lab 5 — Server-side template injection with information disclosure via user-supplied objects

**Level:** Practitioner | **Status:** Solved

## The twist

A different SSTI shape from Labs 1-4: instead of attacker input becoming (or being concatenated into) the template *string* itself, the goal here is to abuse the fact that a vulnerable template is rendered using the app's **full shared context** — meaning sensitive objects the developer never intended to expose (like Django's settings) can sometimes be reached just by naming them, with no sandbox-escape chain required at all.

## The injection point

Same content-manager "Template" editor feature as Lab 3 (`/product/template?productId=1`), logged in as `content-manager`. A raw textarea lets you submit template source directly, with Preview/Save buttons.

## Fingerprinting

1. `{{7*7}}` produced a full **Internal Server Error** with a traceback naming `django.template.base`, `django.template.exceptions.TemplateSyntaxError`, and the exact message `Could not parse the remainder: '*7' from '7*7'`. This confirmed the engine outright: **Django's own template language** (Python).
2. Worth noting the *why* again, same pattern as Lab 4's Handlebars error: Django's `{{ }}` syntax is also deliberately restricted — it only supports variable/attribute lookups (dotted paths) and filters, never arithmetic or function calls with parentheses. `7*7` simply isn't valid syntax to it, so it choked immediately rather than evaluating.
3. Confirmed live evaluation with `{{7}}`, which rendered as a literal `7` — proving the submitted text really is being parsed as a template, not just echoed.

## Finding the leak

Django renders a template using a shared context object, and templates commonly get passed more than just the data they strictly need to display — sometimes including infrastructure objects like the `settings` module (used elsewhere in a real app for feature flags, debug toggles, etc.). If `settings` happens to be reachable by name in that shared context, then `settings.SECRET_KEY` is just an ordinary dotted attribute lookup — exactly the syntax Django's logic-less `{{ }}` *does* support. No function calls, no prototype-chain gymnastics, no parentheses — just asking for the right name:

```
{{settings.SECRET_KEY}}
```

This came back directly with Django's real secret key, solving the lab immediately — no further payload iteration needed once the right name was guessed.

## General lesson

Not every SSTI needs a sandbox-escape or RCE gadget chain. When user input is rendered using the *same context* as the rest of the application (rather than a deliberately narrow, isolated context), check what else might be reachable by name in that context before assuming you need a complex exploit — sensitive objects like a settings/config module are a common, high-value target, and Django's own syntax restrictions (no calls, no arithmetic) don't block simple attribute access at all. As with Lab 4's parser error, the engine's own error message (naming `django.template...` outright) was the fastest way to identify it — confirm the family via a forced error first, then reach for engine-specific context-leaking tricks rather than a generic RCE gadget.

---

[All SSTI labs](./README.md) · [← Lab 4](./lab-04.md) · [Lab 6 →](./lab-06.md)

