# Clickjacking

**Status: Complete — 5/5 labs**

## What is clickjacking?

Clickjacking (UI redressing) tricks a logged-in victim into clicking something they can't see. The attacker's page embeds the real target site in an **invisible iframe** (`opacity` near 0), stacked so the iframe sits visually *above* a decoy element the victim can see (e.g. "Click me"). The victim's click lands at the right pixel coordinates — but because the invisible iframe is on top in the stacking order, the click actually fires on the real site's button underneath, with the victim's own genuine session.

**Why CSRF tokens don't help:** a CSRF token defends against a *forged* request built by attacker JavaScript. Clickjacking never forges anything — it's a real click, on the real page, with the real token already sitting in the form. The attacker never needs to see, steal, or guess the token.

## Labs

Click into each lab for the payload, why it worked, and the debugging story — then use **Next →** at the bottom to keep going.

1. [Basic clickjacking with CSRF token protection](./lab-01.md)
2. [Clickjacking with form input data prefilled from a URL parameter](./lab-02.md)
3. [Clickjacking with a frame buster script](./lab-03.md)
4. [Exploiting clickjacking vulnerability to trigger DOM-based XSS](./lab-04.md)
5. [Multistep clickjacking](./lab-05.md)

## Core technique, reusable across all labs

```html
<style>
    iframe {
        position: relative;
        width: 500px;
        height: 700px;
        opacity: 0.0001;   /* invisible but still fully clickable */
        z-index: 2;        /* iframe ABOVE the decoy — intercepts the click */
    }
    div {
        position: absolute;
        top: Npx;          /* must match the real target element's position */
        left: Npx;
        z-index: 1;        /* decoy BELOW the iframe — only visible through it */
    }
</style>
<div>Click me</div>
<iframe src="https://TARGET-DOMAIN/vulnerable-page"></iframe>
```

See [`tools/clickjacking-overlay-template.html`](../../tools/clickjacking-overlay-template.html) for the working, commented version.

## The single most important debugging technique across all five labs

Guessing pixel coordinates from a screenshot is unreliable. Instead:

1. Temporarily set `opacity: 0.5` (not `0.0001`) so you can see both the real page *and* your decoy at once, and visually compare their positions.
2. For precision, resize your browser to **exactly match the iframe's dimensions** (e.g. 500×700) using Firefox's Responsive Design Mode (Ctrl+Shift+M), confirm with `window.innerWidth` in DevTools console, *then* run:
   ```js
   document.querySelector('button.button').getBoundingClientRect()
   ```
   on the real target page. This gives exact `top`/`left`/`width`/`height` — but **only if measured at the same width the iframe will actually render at**. Measuring in a full-width browser tab gives numbers that don't transfer, since pages reflow differently at different widths.
3. Give the decoy `div` an explicit `width`/`height` matching the real button's box (not just text), so small cross-environment rendering differences don't cause a miss.

## Process gotchas that cost real time

- **`View exploit` (self-test) succeeding is not proof `Deliver exploit to victim` will succeed.** They can diverge due to subtle state/scroll-position differences between your own session and a fresh simulated one.
- **`/my-account` in your own browser never reflects a victim's account changes.** It only ever shows your own (attacker) account. Judge a real solve by the lab's own "Solved" badge.
- **The exploit server's Access Log is the ground truth for "did delivery even happen."** It shows whether the simulated victim (`Mozilla/5.0 (Victim)`) actually fetched your page.
- **Never reuse a test value (email, etc.) between self-testing and the real delivery** — some grading logic only fires on an actual *change*, and a repeated value silently no-ops even though the request technically succeeds.
