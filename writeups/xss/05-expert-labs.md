# Expert-level labs

Five labs treated differently from the rest of the topic: each exploits a specific, documented piece of security research rather than something derivable through normal character-by-character probing. Approach used: read the official solution, then build understanding of *why* it works piece by piece, rather than insisting on from-scratch derivation.

## AngularJS sandbox escape without strings

No `$eval` available, and no quote character can be typed at all. Research technique (originally published by PortSwigger's Gareth Heyes), in two moves:

1. **Manufacture a string with zero quotes.** A bare `toString()` call returns a real string; `.constructor` gives the `String` function; `.prototype` gives the shared `String.prototype`. Overwriting its `.charAt` method with `[].join` (`Array.prototype.join`) silently corrupts AngularJS's internal sandbox validation, since Angular calls `.charAt()` on strings to check expressions are "safe" — once that call does something else, the check stops working for *every* string on the page.
2. **Exploit the now-broken check.** Pipe a value through Angular's `orderBy` filter, with the sort predicate built via `toString().constructor.fromCharCode(...)` — converting plain numbers into literal text (`x=1} } };alert(1)//`) without ever typing a character directly.

```
search=1&toString().constructor.prototype.charAt%3d[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,49,125,32,125,32,125,59,97,108,101,114,116,40,49,41,47,47)=1
```

## AngularJS sandbox escape + CSP

Builds on the above, now also defeating CSP:

```html
<script>
  location='https://TARGET/?search=%3Cinput%20id=x%20ng-focus=$event.composedPath()|orderBy:%27(z=alert)(document.cookie)%27%3E#x';
</script>
```

Two mechanisms:
1. The URL's trailing `#x` fragment matches the injected `<input id=x>`'s id — makes the browser auto-focus it the instant the page loads, no click needed (distinct from `autofocus` or forced-resize triggers).
2. That focus fires `ng-focus`, running `(z=alert)(document.cookie)` — pure AngularJS expression syntax (assignment + invocation, both native to Angular's grammar), not `eval`/`Function()`. Because it runs inside AngularJS's *own already-loaded, CSP-permitted interpreter* rather than creating a new script-execution context, CSP never sees anything to block.

**General CSP lesson:** CSP blocks the creation of *new* script-execution contexts (inline `<script>`, `eval()`, `Function()`) but not ordinary function calls happening inside script that's already loaded and CSP-permitted. A sufficiently expressive client-side framework already on the page can be weaponized to call arbitrary functions without ever touching `eval`/`Function()`.

## Event handlers and `href` both blocked

Closes off both the usual event-trigger route and the `javascript:` URI route in one go. SVG's `<animate>` element can set a target attribute **dynamically at runtime via animation**, rather than as a static attribute in the submitted markup:

```html
<svg><a><animate attributeName="href" values="javascript:alert(1)" /><text x="20" y="20">Click me</text></a></svg>
```

A filter inspecting only the literally-submitted static HTML never catches an `href` that only comes into existence once the animation starts.

## JavaScript URL with characters blocked

Sink: a "Back to Blog" link's `href` is a `javascript:` URI built from the full raw query string. `postId` itself is strictly server-side validated (digits only) — a dead end — but an *extra*, unvalidated parameter showed up reflected in the same string.

Character probing in Repeater revealed `(` `)` `&` `%` are actively **stripped**, while `'` and `` ` `` are merely **percent-encoded** (`'`→`%27`, `` ` ``→`%60`). That encoding looks like neutralization but isn't: because the whole href is a `javascript:` URI, clicking the link makes the browser percent-**decode the entire string** before executing it as JS — turning `%27`/`%60` back into real characters *after* the filter has already run.

```
test='-alert`1337`-'
```

The `'` closes the JS string once decoded; `-alert`1337`-` is a tagged-template-literal call with no `(`/`)` needed (working around the stripped parentheses), sandwiched as a subtraction expression so no semicolon/comment is needed.

## CSP bypass via `report-uri` token injection

Basic `<img src=1 onerror=alert(1)>` reflects unescaped but is blocked — CSP `script-src 'self'` flatly disallows inline event handlers. The real bypass needed a **second** injection point: the CSP header itself contained `report-uri /csp-report?token=...`, and `token` was reflected unescaped directly into that header value — allowing a literal `;` to terminate the `report-uri` directive early and append a brand-new one.

```
?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

`script-src-elem` is **more specific** than `script-src` (it governs only `<script>` elements, as opposed to `script-src-attr` for inline event-handler attributes). Declaring it fresh with only `'unsafe-inline'` and no `'self'` **fully replaces** the fallback policy for script elements, re-enabling inline `<script>` execution despite the original `script-src 'self'` still present elsewhere in the header.

**Lesson:** check *every* directive in a CSP header for a reflected, attacker-controllable value — not just `script-src`. `report-uri`/`report-to` look like "just logging" infrastructure and are easy to overlook as an attack surface.
