# Lab 4 — Clickjacking: Exploiting clickjacking vulnerability to trigger DOM-based XSS

**Level:** Practitioner | **Status:** Solved

By far the most involved clickjacking lab — combines every prior clickjacking skill with DOM XSS. Goal: trigger a click that fires `print()`.

## Finding the sink

The "Submit feedback" form posts via AJAX (`XMLHttpRequest`, not a full page reload) through `/resources/js/submitFeedback.js`. Reading that script's source directly revealed the bug:

```js
feedbackResult.innerHTML = "Thank you for submitting feedback" + (name ? ", " + name : "") + "!";
```

The submitted `name` field is concatenated straight into `innerHTML` with zero escaping — and critically, `name` comes from the client-side `FormData` itself (`data.get('name')`), not anything server-validated. The injection fires purely client-side, the instant the submit handler runs.

**Payload:** `<img src=1 onerror=print()>` as the Name value. When `innerHTML` renders the broken image tag, `onerror` fires.

## Combining with clickjacking

Same URL-parameter-prefill trick as [Lab 2](./lab-02.md) — all four required fields (`name`, `email`, `subject`, `message`) prefilled via query string on the iframe's `src`, with `<`, `>`, and space URL-encoded as `%3C`/`%3E`/`%20`. Decoy "Click me" positioned over the real "Submit feedback" button. No `sandbox` needed — this page has no frame buster.

## The debugging saga

Self-tests (`View exploit`) kept succeeding while `Deliver exploit to victim` kept silently failing. Root causes, found in sequence:

1. **Coordinates measured at the wrong viewport width.** `document.querySelector('button.button').getBoundingClientRect()` in DevTools console gives exact numbers — but only when measured in a browser window *resized to match the iframe's actual dimensions* (500×700). Measuring at full tab width gives numbers that don't transfer, since the page reflows differently at different widths.
2. **The exploit server's Access Log** (next to Store/View/Deliver) is the way to confirm the simulated victim actually fetched the delivered page at all — distinguishing "never reached the victim" from "reached them but the click missed."
3. **Decoy size matters.** Giving the decoy `div` an explicit `width`/`height` matching or exceeding the real button's box (not just wrapping short text) makes the attack far more tolerant of small cross-environment rendering differences.
4. **The official solution's template has literal placeholders** (`$width_value`, `$height_value`, `$opacity`, `$top_value`, `$side_value`, `YOUR-LAB-ID`) that must *all* be substituted. Pasting it unmodified silently delivers a broken page with no error shown anywhere.
5. **The actual root cause:** the official template's iframe `src` ends with a **`#feedbackResult` URL fragment**, which makes the browser auto-scroll the framed page to that element on load — shifting where the Submit button renders in the viewport compared to loading the bare URL. The coordinates were calibrated assuming that auto-scrolled state. Omitting the fragment left the decoy aligned against the wrong scroll position for a victim's fresh page load — even though self-tests happened to pass, by coincidence of the self-test session's existing scroll state. Re-adding `#feedbackResult` to the end of the iframe's `src` fixed it immediately.

## Working exploit shape

```html
<div style="position:absolute; top:$top_value; left:$side_value; z-index:1; width:$width_value; height:$height_value;">Click me</div>
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/feedback?name=%3Cimg%20src%3D1%20onerror%3Dprint()%3E&email=a@a.com&subject=x&message=x#feedbackResult"
        style="position:relative; width:500px; height:700px; opacity:0.0001; z-index:2;"></iframe>
```

## Lesson

`View exploit` (self-test) succeeding is **not** proof `Deliver exploit to victim` will succeed — they can diverge due to subtle state/scroll-position differences between your own session and a fresh simulated one, even with byte-identical stored HTML. When an official solution's exploit URL includes a URL fragment (`#something`), treat it as load-bearing, not decorative — it can be silently responsible for the exact scroll/layout state the given pixel coordinates assume.

---

[← Lab 3](./lab-03.md) · [All Clickjacking labs](./README.md) · [Lab 5 →](./lab-05.md)
