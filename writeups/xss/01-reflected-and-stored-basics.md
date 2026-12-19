# Reflected & Stored XSS — basics

The starting pair every XSS topic opens with. No filters, no encoding — the point is recognizing the fundamental difference between the two.

## Reflected XSS into HTML context with nothing encoded

The simplest possible case: whatever you send in a parameter comes straight back into the HTML body, completely unescaped.

```html
<script>alert(1)</script>
```

## Stored XSS into HTML context with nothing encoded

Same idea, but persisted — submitted via a blog comment field and rendered every time the page loads afterward.

```html
<script>alert('XSS')</script>
```

**Key practical difference between reflected and stored, beyond the payload itself:** timing and persistence. A reflected payload only has to work in the response to *your own request*. A stored payload has to still be there — and still execute — when the page is loaded again later. Always re-visit/reload the page after submitting a stored payload, rather than expecting it to fire on submission itself.
