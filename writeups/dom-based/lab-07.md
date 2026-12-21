# Lab 7 — DOM-based: Clobbering DOM attributes to bypass HTML filters

**Level:** Expert | **Status:** Solved

## The setup

This lab uses the **HTMLJanitor** library, which is itself vulnerable to DOM clobbering. Goal: construct a vector that bypasses the filter and uses DOM clobbering to inject a vector that calls `print()`. Note: the intended solution only works in Chrome, not Firefox.

## Mechanism

HTMLJanitor filters which HTML attributes survive sanitization by checking its own internal `attributes` allow-list property — but that property is just a regular object property, and can be **clobbered** the same way as any other unguarded global.

## Payload (submitted as a blog comment)

```html
<form id=x tabindex=0 onfocus=print()><input id=attributes>
```

The nested `<input id=attributes>` clobbers the library's own `attributes` property (same nested-same-id/name-matching mechanism as [Lab 6](./lab-06.md)), breaking its filtering logic so that `onfocus=print()` — an attribute HTMLJanitor would normally strip — survives untouched on the `<form>` element.

## Trigger

Browsers auto-focus (and scroll to) whatever element matches a URL fragment, so navigating to a URL ending in `#x` focuses the `<form id="x">`, firing its `onfocus` handler.

## Exploit server body

```html
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/post?postId=YOUR-POST-ID" onload="if (!window.x) { window.x = 1; setTimeout(function() { document.querySelector('iframe').src += '#x' }, 500) }"></iframe>
```

- `postId` must match the exact blog post the comment was submitted to.
- The `onload` handler waits 500ms (via `setTimeout`) before appending `#x` to the iframe's own `src` — the delay ensures the comment has actually rendered into the DOM before the fragment-triggered focus fires.
- The `window.x` flag guard prevents an infinite loop once the fragment is added and `onload` fires again.

## General lesson (extends the previous lab's)

DOM clobbering isn't limited to clobbering variables a *page's own* script reads — it can also clobber internal properties of a **third-party sanitizer library** itself, defeating the sanitizer's own filtering logic from the inside, as long as that library doesn't defensively guard its own config/state objects against being overwritten by whatever HTML it's in the middle of processing.

---

[← Lab 6](./lab-06.md) · [All DOM-based labs](./README.md)
