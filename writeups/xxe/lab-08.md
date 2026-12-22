# Lab 8 — XXE: Exploiting XXE via image file upload

**Level:** Practitioner | **Status:** Solved

## Disguised XML: image upload as an attack surface

A blog's "attach an avatar to your comment" feature processes uploaded images through the Apache Batik library. SVG is just XML under the hood, so an "image upload" field is really an XML-file upload in disguise.

## Technique: a malicious SVG

Craft a valid SVG file containing a DOCTYPE with a classic external file-read entity, with a `<text>` element that displays the entity's value directly on the rendered image:

```xml
<?xml version="1.0" standalone="yes"?>
<!DOCTYPE test [ <!ENTITY xxe SYSTEM "file:///etc/hostname"> ]>
<svg width="900" height="200" xmlns="http://www.w3.org/2000/svg">
    <text x="30" y="100" font-size="40" font-family="monospace" letter-spacing="15">&xxe;</text>
</svg>
```

Upload this as the avatar via the real browser file-picker, and Batik renders it server-side into a PNG that visually displays the leaked file's content.

## Mistakes and detours along the way

1. **Hand-crafting the multipart upload in Burp Repeater failed silently.** Repeatedly produced comments with no avatar `<img>` at all. Confirmed via DevTools that the comment's HTML had no `<img>` tag whatsoever — the upload wasn't reaching the server intact. Switched to using the real upload form in the browser instead, which worked immediately (confirmed by a genuine `<img src="/post/comment/avatars?filename=N.png">` appearing in the comment markup). Lesson: manually-typed multipart bodies in a request-editor are fragile for file uploads — let the browser construct the request.

2. **zsh bracketed-paste glitch while preparing the SVG file on disk.** A `cat > file << 'EOF'` heredoc got stuck because pasting into the terminal inserted literal bracketed-paste escape sequences (`^[[200~`) instead of being swallowed invisibly — zsh wasn't configured to interpret the paste-mode marker. Switched to `nano`, which handled the paste correctly. Visually confirmed the buffer's contents in a screenshot *before* saving — worth doing anytime a paste operation seems suspect, since a silently-empty file (0 bytes) looks identical to a successful save until you check.

3. **Illegible, overlapping rendered text cost a wrong "Submit solution" guess.** The first two renders had cramped/overlapping character glyphs in the output PNG. Simply enlarging the font/canvas alone didn't fix it — needed `font-family="monospace"` and `letter-spacing="15"` to force visual separation between characters, plus nudging `x` off `0` so the first character wasn't clipped by the image's left edge.

Final correctly-rendered hostname: `ed8081e273bd`.

## General lesson

"Image upload" features are a classic disguised-XML attack surface whenever the processing library parses vector formats (SVG) that are secretly XML. And when rendering leaked text onto an image for visual exfiltration, explicitly control font, spacing, and position — default rendering often overlaps or clips characters, turning a successful exploit into an unreadable result.

---

[← Lab 7](./lab-07.md) · [All XXE labs](./README.md) · [Lab 9 →](./lab-09.md)

