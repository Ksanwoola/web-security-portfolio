# Cross-Site Scripting (XSS)

**Status: Complete — 30/30 PortSwigger labs**

XSS write-ups are grouped by sink/context family rather than one file per lab, since many labs share a mechanism and the interesting part is the *pattern*, not each individual payload. Five sub-pages:

- [Reflected & Stored basics](./01-reflected-and-stored-basics.md)
- [DOM-based XSS](./02-dom-based-xss.md)
- [XSS contexts (filter/encoding bypasses)](./03-xss-contexts.md)
- [Exploiting XSS (full attack chains)](./04-exploiting-xss.md)
- [Expert-level labs (CSP bypasses, sandbox escapes)](./05-expert-labs.md)

## The core mental model

Every XSS lab is answering the same two questions:

1. **Where does attacker-controlled data land?** (the *sink* — HTML body, an attribute, a `<script>` string, a JS template literal, a JSON blob inside a script, a framework expression like AngularJS `{{ }}`)
2. **What, if anything, strips or encodes dangerous characters before it gets there?** (the *filter* — and critically, filters are almost never "all encoding everywhere"; they target specific characters, and the gap is whatever they miss)

Once you know the sink and the filter's exact blind spot, the payload shape mostly writes itself.

## Reusable playbook (apply to any new reflection you find)

1. **Confirm it's your input with a trivial canary first** (`xsstest123`) before trying any payload — don't skip straight to constructing an attack.
2. **View raw page source**, not the rendered DOM, to see the *actual* sink: is it HTML body text, inside `value="..."`, inside a `<script>` block, inside a template literal, inside a JSON object?
3. **Character-by-character probe the filter** in Burp Repeater: send `<`, `>`, `'`, `"`, `` ` ``, `\` one at a time and read the raw response — is each one stripped, HTML-entity-encoded, backslash-escaped, or passed through untouched? Never assume full encoding from one failed attempt.
4. **Pick the payload family that matches both the sink and the filter gap** — see the sub-pages for the full decision tree.
5. **If it's reflected (not stored), it must be delivered via the exploit server** — pasting it into an unrelated field (like a comment box) just shows it as inert text if that field isn't the actual sink.
6. **Check whether the trigger needs interaction.** A self-triggered mouse event (`onclick`, `onmouseover`) may not fire for an automated victim/scanner — prefer `onload`, `onerror`, `autofocus`+`onfocus`, or a forced `onresize` for labs that must fire with zero interaction.

See [`notes/xss-sink-reference.md`](../../notes/xss-sink-reference.md) for the full sink-by-sink payload reference table.
