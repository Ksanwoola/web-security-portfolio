# Lab 1 — Clickjacking: Basic clickjacking with CSRF token protection

**Level:** Apprentice | **Status:** Solved

## The setup

`/my-account` renders both a `change-email-form` and a `delete-account-form`, each with its own hidden `csrf` token (confirmed via Burp Repeater). The delete-account action *is* CSRF-protected — which is exactly the point: clickjacking doesn't care.

## Why CSRF protection doesn't matter here

CSRF defends against a *forged* request an attacker's script builds and submits on the victim's behalf. Clickjacking never builds a request — it tricks the victim into submitting the real form themselves, token and all, just not where they think they're clicking.

## Exploit

```html
<style>
  iframe { position:relative; width:500px; height:700px; opacity:0.0001; z-index:2; }
  div    { position:absolute; top:490px; left:60px; z-index:1; }
</style>
<div>Click me</div>
<iframe src="https://TARGET-LAB-ID.web-security-academy.net/my-account"></iframe>
```

The iframe loads the real, authenticated `/my-account` page nearly invisible, stacked above a decoy div. A click lands on the real "Delete account" button underneath.

## How alignment was actually found

The first attempt (invisible from the start) appeared to do nothing — no way to tell if the click was even landing near the button. The fix: temporarily set `opacity: 0.5` so both the decoy div *and* the real page are visible at once. This makes the actual pixel offset between "Click me" and the real "Delete account" button directly readable off the screen. Adjusted `top`/`left` accordingly, confirmed overlap, then dropped `opacity` back down.

## Lesson

When a clickjacking overlay seems to do nothing, don't guess coordinates blind — temporarily raise the iframe's opacity, visually compare where the decoy and the real target sit, adjust, then lower opacity again once confirmed.

---

[All Clickjacking labs](./README.md) · [Lab 2 →](./lab-02.md)
