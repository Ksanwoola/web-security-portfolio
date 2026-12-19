# DOM-based XSS

DOM XSS lives entirely in client-side JavaScript — the server does nothing wrong. The page's own JS reads a **source** (`location.search`, `location.hash`, `document.referrer`) and writes it unsanitized into a dangerous **sink** (`document.write`, `innerHTML`, `eval`, a jQuery selector, etc). The vulnerability never touches the server at all.

## `document.write` sink, `location.search` source

```
'"><svg onload=alert(1)>'
```

## `innerHTML` sink, `location.search` source

```html
<img src=x onerror=alert(1)>
```

**Why not `<svg onload=...>` here:** `onerror` only fires when a resource actually fails to load — a bare `<svg onerror=...>` with nothing to load has nothing to error on, so it silently does nothing. `<img src=x>` guarantees a load failure (`x` isn't a real image), reliably firing `onerror`. Also worth remembering: `innerHTML` never executes injected `<script>` tags at all (unlike `document.write`, which does) — event-handler attributes on other elements still fire fine.

## jQuery anchor `href` sink, `location.search` source

```
javascript:alert(document.cookie)
```

A `javascript:` URI run as code when the link is clicked, instead of navigating anywhere. Needs a victim click — it's not automatic like `onload`/`onerror`.

## jQuery selector sink, `hashchange` event

The hardest DOM XSS lab in the topic. jQuery's `$()` selector function has a dangerous quirk: if the string passed to it *looks like* it starts with an HTML tag (`<...>`), jQuery parses and inserts it as HTML instead of treating it as a CSS selector — a distinct sink from `innerHTML`/`document.write`, exploited the same way with event-handler tags.

The extra wrinkle: this sink only reacts to a `hashchange` *event* firing after page load, not to whatever hash the page loaded with. Directly visiting a URL with the payload already in the hash does nothing — the listener wasn't attached yet. Delivery requires the exploit server: an iframe loads the target with a bare hash, then an `onload` handler changes the hash via JS (`this.src += '...'`) — the act of the hash *changing* after load is what fires `hashchange`.

```html
<iframe src="https://TARGET/#" onload="this.src+='<img src=1 onerror=print()>'"></iframe>
```

## `document.write` sink inside a `<select>` element

New wrinkle: anything nested inside `<select>...</select>` is treated as plain dropdown-option text by the browser — tags/event-handlers placed there don't execute.

```
</option></select><img src=x onerror=alert(1)>
```

Close the select out completely first, *then* add a real tag after it.

## AngularJS `{{ }}` expression sink

AngularJS scans elements carrying `ng-app` and evaluates `{{ double curly brace }}` content as a live expression — no tags needed at all. AngularJS sandboxes a bare `{{alert(1)}}`, so the working payload walks the JS prototype chain:

```
{{constructor.constructor('alert(1)')()}}
```

The string passed to `constructor.constructor(...)` is the literal *body* of a newly-constructed function (must be real code, e.g. `'alert(1)'`), and the final call needs empty parens `()` to execute that constructed function — not `(1)`, which would be passing `1` as a meaningless argument.

## Stored DOM XSS — non-global `.replace()` filter bypass

`/resources/js/loadCommentsWithVulnerableEscapeHtml.js`'s `escapeHTML()` did:

```js
html.replace('<', '&lt;').replace('>', '&gt;')
```

No `g` flag — only the *first* `<` and first `>` in a string get escaped. Bypass: prepend a dummy `<>` pair to soak up the one-time replace, then the real payload passes through untouched:

```
<><img src=1 onerror=alert(1)>
```

**General lesson:** when a stored field appears "safe" because a payload didn't fire, check the actual filter code before pivoting to a different field or a more complex workaround. A `.replace()`-style filter has a well-known simple bypass — a single failed attempt doesn't rule out a field.

## Reflected DOM XSS — JSON-in-script sink

A fourth, distinct sink family: input reflected inside a JSON-like object literal embedded in a `<script>` block and evaluated as code (not plain HTML/attribute/JS-string-literal).

```
\"-alert(1)}//
```

`\"` escapes out of the embedded string, `-alert(1)` turns the remainder into a JS expression, `}` closes the enclosing object, `//` comments out any trailing original code.
