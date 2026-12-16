# Chapter 04 — Headings, Paragraphs and Text

## Learning objectives
Use headings, paragraphs, emphasis, quotations, code, and line breaks appropriately.

## Theory
Use headings `h1` through `h6` to express a logical content hierarchy. Do not choose a heading merely because of its default visual size. A page commonly has one main `h1`, followed by nested section headings.

- `<p>`: paragraph.
- `<strong>`: strong importance.
- `<em>`: stress emphasis.
- `<mark>`: highlighted/relevant text.
- `<small>`: side comments or small print.
- `<blockquote>`: longer quotation.
- `<q>`: short inline quotation.
- `<code>`: inline code.
- `<pre>`: preformatted text.
- `<br>`: line break when the break is part of the content (not for spacing).
- `<hr>`: thematic break.

## Example
```html
<h1>HTML Notes</h1>
<h2>Text semantics</h2>
<p>Use <strong>strong</strong> for importance and <em>em</em> for stress.</p>
<blockquote cite="https://example.com">
  Semantic markup gives content meaning.
</blockquote>
<p>Use <code>&lt;p&gt;</code> for a paragraph element.</p>
```

## Questions and answers
1. **How many heading levels exist?** — Six, from `h1` to `h6`.
2. **Should headings be selected for appearance?** — No. Select them for document structure; style with CSS.
3. **`strong` vs `b`?** — `strong` conveys importance; `b` draws attention without adding importance.
4. **`em` vs `i`?** — `em` conveys stress emphasis; `i` marks text in an alternate voice/mood or technical term.
5. **When should `<br>` be used?** — For meaningful line breaks such as an address or poem, not layout spacing.

## Exercises
1. Write a short article with an `h1`, two `h2` sections, and paragraphs.
2. Use `strong`, `em`, `mark`, and `code` correctly.
3. Add a quotation using `blockquote`.
