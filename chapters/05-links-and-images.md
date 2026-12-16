# Chapter 05 — Links and Images

## Learning objectives
Create links, link to page sections, display images, and write useful alternative text.

## Links
The anchor element uses `href` to specify its destination:
```html
<a href="https://developer.mozilla.org/">Read HTML documentation</a>
<a href="contact.html">Contact</a>
<a href="#faq">Jump to FAQ</a>
```
Use descriptive link text. For a new tab, use `target="_blank"` and include `rel="noopener"` (often `noreferrer` too).

## Images
```html
<img src="images/cat.jpg" alt="A ginger cat sitting on a windowsill" width="600">
```
- `src` gives the image URL/path.
- `alt` provides a text alternative.
- Use empty `alt=""` for purely decorative images that should be ignored by assistive technology.
- Use sensible dimensions to reserve layout space and reduce layout shift.

## Questions and answers
1. **Which attribute specifies a link destination?** — `href`.
2. **Which element creates a hyperlink?** — `<a>`.
3. **Which attribute provides image alternative text?** — `alt`.
4. **Why is descriptive link text important?** — It communicates destination/purpose, including when links are read out of context.
5. **What does `target="_blank"` do?** — It requests that the link open in a new browsing context, usually a new tab.

## Exercises
1. Link your page to a second local HTML page.
2. Add a navigation link that jumps to a section with `id="faq"`.
3. Add one informative image with useful alt text and one decorative image with empty alt text.
