# Cross-Site Scripting (XSS)

**Status: Complete — 30/30 PortSwigger labs**

Every XSS lab is really answering two questions:

1. **Where does attacker-controlled data land?** (the *sink* — HTML body, an attribute, a `<script>` string, a JS template literal, a JSON blob inside a script, a framework expression like AngularJS `{{ }}`)
2. **What, if anything, strips or encodes dangerous characters before it gets there?** (the *filter* — almost never "all encoding everywhere"; the gap is whatever it misses)

Once you know the sink and the filter's exact blind spot, the payload shape mostly writes itself.

## Labs

Click into each lab for the payload and why it worked — then use **Next →** at the bottom to keep going.

### Reflected & stored basics
1. [Reflected XSS into HTML context with nothing encoded](./lab-01.md)
2. [Stored XSS into HTML context with nothing encoded](./lab-02.md)

### DOM-based XSS
3. [DOM XSS in document.write sink using source location.search](./lab-03.md)
4. [DOM XSS in innerHTML sink using source location.search](./lab-04.md)
5. [DOM XSS in jQuery anchor href attribute sink using location.search source](./lab-05.md)
6. [DOM XSS in jQuery selector sink using a hashchange event](./lab-06.md)
10. [DOM XSS in document.write sink using source location.search inside a select element](./lab-10.md)
11. [DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded](./lab-11.md)
12. [Stored DOM XSS](./lab-12.md)
13. [Reflected DOM XSS](./lab-13.md)

### XSS contexts (filter/encoding bypasses)
7. [Reflected XSS into attribute with angle brackets HTML-encoded](./lab-07.md)
8. [Stored XSS into anchor href attribute with double quotes HTML-encoded](./lab-08.md)
9. [Reflected XSS into a JavaScript string with angle brackets HTML encoded](./lab-09.md)
14. [Reflected XSS into HTML context with most tags and attributes blocked](./lab-14.md)
15. [Reflected XSS into HTML context with all tags blocked except custom ones](./lab-15.md)
16. [Reflected XSS with some SVG markup allowed](./lab-16.md)
17. [Reflected XSS in canonical link tag](./lab-17.md)
18. [Reflected XSS into a JS string with single quote and backslash escaped](./lab-18.md)
19. [Reflected XSS into a JS string, angle brackets/double quotes encoded, single quote escaped](./lab-19.md)
20. [Stored XSS into onclick event, everything escaped](./lab-20.md)
21. [Reflected XSS into a template literal, everything Unicode-escaped](./lab-21.md)

### Exploiting XSS (full attack chains)
22. [Exploiting XSS to steal cookies](./lab-22.md)
23. [Exploiting XSS to capture passwords](./lab-23.md)
24. [Exploiting XSS to bypass CSRF defenses](./lab-24.md)

### Expert-level labs (CSP bypasses, sandbox escapes)
25. [Reflected XSS with AngularJS sandbox escape without strings](./lab-25.md)
26. [Reflected XSS with AngularJS sandbox escape and CSP](./lab-26.md)
27. [Reflected XSS with event handlers and href attributes blocked](./lab-27.md)
28. [Reflected XSS in a JavaScript URL with some characters blocked](./lab-28.md)
29. [Reflected XSS protected by very strict CSP, with dangling markup attack](./lab-29.md)
30. [Reflected XSS protected by CSP, with CSP bypass](./lab-30.md)

## Reusable playbook (apply to any new reflection you find)

1. **Confirm it's your input with a trivial canary first** (`xsstest123`) before trying any payload.
2. **View raw page source**, not the rendered DOM, to see the *actual* sink.
3. **Character-by-character probe the filter** in Burp Repeater: `<`, `>`, `'`, `"`, `` ` ``, `\` one at a time — stripped? encoded? escaped? passed through?
4. **Pick the payload family that matches both the sink and the filter gap** — see [`notes/xss-sink-reference.md`](../../notes/xss-sink-reference.md) for the full decision table.
5. **If it's reflected (not stored), deliver via the exploit server** — an unrelated field just shows it as inert text if that field isn't the actual sink.
6. **Check whether the trigger needs interaction** — prefer `onload`, `onerror`, `autofocus`+`onfocus`, or a forced `onresize` for labs that must fire with zero interaction.
