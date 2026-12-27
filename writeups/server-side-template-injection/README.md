# Server-Side Template Injection (SSTI)

**Status: In progress — 6/7 labs solved** (sidebar confirms 7 labs total in this topic: one EXPERT lab remains — "with a custom exploit")

Template engines (Jinja2, Twig, Freemarker, ERB, Velocity, Tornado, and others) combine a fixed template with user-supplied data to produce the final HTML. SSTI happens when user input is concatenated directly into the *template source* — the text the engine parses as template syntax — rather than passed in as an ordinary data value. The engine then evaluates attacker input as code, not as a literal string.

Detection is simple in concept: submit something that's meaningless as plain text but meaningful as template syntax — `${7*7}` or `{{7*7}}` — and see whether the response echoes it literally or evaluates it to `49`. Which syntax family evaluates (`${ }`, `{{ }}`, `<% %>`, etc.) narrows down which engine is in play.

Unlike client-side AngularJS template injection (covered earlier in the XSS topic, exploitable entirely in the browser), SSTI runs on the server — and because template engines frequently expose a path to calling arbitrary functions or methods, it can often escalate from "evaluate an expression" to full remote code execution.

## Labs

1. [Basic server-side template injection](./lab-01.md) — Practitioner (ERB)
2. [Basic server-side template injection (code context)](./lab-02.md) — Practitioner (Tornado)
3. [Server-side template injection using documentation](./lab-03.md) — Practitioner (FreeMarker, engine not given)
4. [Server-side template injection in an unknown language with a documented exploit](./lab-04.md) — Practitioner (Handlebars)
5. [Server-side template injection with information disclosure via user-supplied objects](./lab-05.md) — Practitioner (Django)
6. [Server-side template injection in a sandboxed environment](./lab-06.md) — EXPERT (FreeMarker)

## Cross-cutting lessons

- The detection probe only tells you injection exists and (via which syntax evaluates) which engine family you're likely dealing with — the actual exploitation technique (file read/write, command execution) is specific to that engine's own feature set and has to be looked up or reasoned out separately.
- ERB's `<%= %>` block runs **genuine Ruby**, not a restricted expression language — anything Ruby can do (including calling built-in library methods like `File.delete`) is available once evaluation is confirmed.
- A bare, undefined word used as a function argument (e.g. `path` instead of an actual quoted file path) throws `undefined local variable or method` — the engine is telling you it needs a real value, not a placeholder-looking identifier.
- "Code context" doesn't always mean you own the *entire* template source — the app can wrap your raw value in its own fixed `{{ }}`. A syntax error whose generated code is missing an expected opening delimiter is the signal: close the implicit wrapper first (`}}`), add your own fresh directives, and let the app's own trailing `}}` close the last one.
- When the engine isn't named, fingerprint in two stages: a generic syntax probe (`{{ }}` vs `${ }`) narrows the family, then an engine-specific built-in (e.g. FreeMarker's `.now`) nails the exact engine. A malformed probe that gives no visible error doesn't mean the app isn't vulnerable — fall back to a positive-identification built-in instead. Once the engine is known, its own documentation is the fastest route to a code-execution gadget (e.g. FreeMarker's `?new` plus its own `freemarker.template.utility.Execute` class).
- When no common syntax family evaluates at all (`{{ }}` and `${ }` both just echo literally), don't give up on the parameter — force an error instead. A parser stack trace can be the single fastest fingerprinting signal available (it named the exact library and runtime version outright for Handlebars/Node.js here).
- Some engines (Handlebars) are deliberately "logic-less" and have no built-in arbitrary-code primitive at all — reaching RCE needs a specific, publicly-documented exploit chain (walking the JS prototype chain via `{{#with}}`/`{{lookup}}` to reach `child_process.exec`), not a short one-liner.
- When pasting a long, special-character-heavy payload into an HTTP request by hand keeps silently breaking (raw line breaks corrupting request framing, stray leftover text, truncation during manual edits), stop fighting the raw text editor and use the tool's structured parameter editor instead (e.g. Burp's Inspector "Request query parameters" panel) — it handles encoding correctly and can't lose part of the value mid-edit.
- Not every SSTI needs a sandbox-escape or RCE gadget chain: when a template renders using the app's *full shared context* rather than an isolated one, a sensitive object (like Django's `settings` module) may be reachable by plain dotted attribute access, with nothing more exotic than guessing the right name — even in an engine (Django) whose `{{ }}` syntax deliberately blocks arithmetic and function calls, same restricted-syntax pattern as Handlebars.
- A sandbox that only restricts one specific mechanism (FreeMarker's `?new` class-instantiation built-in, gated via `TemplateClassResolver`) can be worthless if the engine exposes any other route to the same underlying platform's objects — here, calling an ordinary method (`.getClass()`) on an object the app already placed in context, then walking pure Java reflection (`getProtectionDomain()` → `getCodeSource()` → `getLocation()` → URI-resolve an arbitrary path → `openStream()`/`readAllBytes()`) with no `?new` anywhere in the chain. A stack trace naming the exact resolver/built-in that threw (`TemplateClassResolver`, `NewBI`) is a strong clue the block is narrower than it looks.
