# Lab 6 — DOM-based: Exploiting DOM clobbering to enable XSS

**Level:** Expert | **Status:** Solved

## The setup

The comment functionality allows "safe" HTML (sanitized via DOMPurify) — the task is to construct an HTML injection that **clobbers a variable**, and use that to call `alert()`. A genuinely different, harder bug class than everything else in this topic.

## What is DOM clobbering?

Browsers automatically expose HTML elements carrying an `id`/`name` attribute as global JavaScript variables, with zero script required — `<a id="config">` makes `window.config` refer to that element. If a page's own script reads a global variable it never explicitly declared (or only conditionally defines), and an attacker can inject arbitrary-but-"safe" HTML (no `<script>`, no event handlers — nothing a sanitizer would flag), the attacker can substitute their own DOM element in place of whatever the script expected.

## Vulnerable code

`/resources/js/loadCommentsWithDomClobbering.js`:

```js
let defaultAvatar = window.defaultAvatar || {avatar: '/resources/images/avatarDefault.svg'};
let avatarImgHTML = '<img class="avatar" src="' + (comment.avatar ? escapeHTML(comment.avatar) : defaultAvatar.avatar) + '">';
```

`comment.avatar` is never actually settable from the real comment form, so the `defaultAvatar.avatar` fallback always runs — and critically, **only the `comment.avatar` branch is escaped**. The fallback path is concatenated into the `src` attribute completely raw.

## The clobbering technique

Two anchor tags sharing the same `id="defaultAvatar"` get grouped into a DOM collection. The inner one additionally carries `name="avatar"`, which resolves `window.defaultAvatar.avatar` to that specific inner `<a>` element. Concatenating a DOM element into a string calls its `.toString()` — and anchor elements specifically stringify to their own `.href`.

## The sanitizer bypass

The comment body goes through DOMPurify (v2.0.15) before being inserted via `innerHTML`, which would normally neutralize a literal `"` inside a normal `http(s)` href. But DOMPurify doesn't apply that quote-encoding to a `cid:` URI scheme, since it isn't treated as a "dangerous" scheme needing the same sanitization. Encoding the quote as the HTML entity `&quot;` inside the `href` lets it survive as a literal `"` once parsed.

## Payload

```html
<a id=defaultAvatar><a id=defaultAvatar name=avatar href="cid:&quot;onerror=alert(1)//">
```

This stringifies to `cid:"onerror=alert(1)//`, which lands in `<img src="cid:"onerror=alert(1)//">`:
- the embedded `"` closes the `src` attribute early
- `onerror=alert(1)` becomes a genuine new attribute on the same `<img>` tag
- `//` neutralizes the trailing junk
- the invalid `cid:` src fails to load, firing `onerror`

## Process note

Had to submit **two** comments in sequence (the clobbering-anchor payload first, then any second comment) and reload. The first comment's clobbering anchors must already be present in the DOM before a *later* comment's own avatar-fallback code runs — a single comment can't clobber its own rendering pass.

## General lesson (the single most important one for this bug class)

DOM clobbering payloads need **no script tags and no event handlers** to plant the clobbering structure itself — only a nested pair of same-`id` elements. That's exactly why sanitizers that only strip "obviously dangerous" markup can still be bypassed. The danger is entirely in what the *page's own JavaScript* does with an attacker-controlled global variable it never expected to be overwritable, not in the injected markup looking dangerous by itself.

---

[← Lab 5](./lab-05.md) · [All DOM-based labs](./README.md) · [Lab 7 →](./lab-07.md)
