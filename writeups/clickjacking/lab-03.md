# Lab 3 — Clickjacking: Clickjacking with a frame buster script

**Level:** Apprentice | **Status:** Solved

## The new defense

The framed page runs a **frame-busting script** — JS that detects it's loaded inside someone else's iframe and tries to forcibly escape (e.g. redirecting the whole top-level window back to itself).

## The bypass

The `<iframe>` tag's own `sandbox` attribute. Present with no value, it locks a framed page down completely (no scripts, no form submission, no top-level navigation). Listing specific keywords re-enables only those capabilities.

```html
<style>
  iframe { position:relative; width:500px; height:700px; opacity:0.0001; z-index:2; }
  div    { position:absolute; top:490px; left:60px; z-index:1; }
</style>
<div>Click me</div>
<iframe src="https://TARGET-LAB-ID.web-security-academy.net/my-account?email=hacker@attacker-website.com"
        sandbox="allow-forms"></iframe>
```

`sandbox="allow-forms"` permits the form to actually submit (needed for the click-through to work) while leaving everything else — crucially, top-level navigation — blocked. Since `allow-scripts` is deliberately **not** included, the frame-buster script can't even execute inside the sandbox, so there's no escape attempt to neutralize in the first place. This is simpler and more robust than allowing scripts to run and trying to block their navigation attempt after the fact.

## Mistakes made along the way

1. First tried `sandbox="allow-forms"` **inside the CSS `iframe { }` rule**. `sandbox` is an HTML attribute (what an element is *allowed to do*), not a CSS property (how it *looks*) — it has no effect there and can break the stylesheet's parsing.
2. A stray duplicated `.` in the lab-ID placeholder persisted across several attempts — the same "placeholder not fully replaced" mistake pattern from earlier XSS labs.
3. Omitted the `src` attribute's closing `"` before `sandbox=` started, so both attributes' values ran together into one broken unterminated string, corrupting the whole tag.
4. Forgot to re-add the `?email=` prefill parameter on the first working-sandbox attempt.

## Lesson

HTML attributes and CSS properties are fundamentally different mechanisms (what an element is allowed to do vs. how it's rendered) and belong in different places. When stacking multiple quoted attributes on one tag, make sure each one's quotes are fully closed before the next begins.

---

[← Lab 2](./lab-02.md) · [All Clickjacking labs](./README.md) · [Lab 4 →](./lab-04.md)
