# Chapter 08 — Semantic HTML

## Theory
Semantic HTML uses elements that describe the role of content. It improves document clarity, accessibility, maintainability, and can help search engines understand page structure.

Important elements:
- `<header>`: introductory content for a page or section.
- `<nav>`: major navigation links.
- `<main>`: dominant page content (normally one visible main per page).
- `<section>`: thematic grouping, usually with a heading.
- `<article>`: self-contained composition.
- `<aside>`: complementary content.
- `<footer>`: footer for a page or section.
- `<figure>` and `<figcaption>`: self-contained media/content and its caption.

```html
<body>
  <header><h1>Student Journal</h1></header>
  <nav aria-label="Main navigation">
    <a href="/">Home</a><a href="/articles">Articles</a>
  </nav>
  <main>
    <article>
      <h2>Why semantic HTML matters</h2>
      <p>Meaningful elements help people and tools understand content.</p>
    </article>
  </main>
  <footer><p>&copy; 2026 Student Journal</p></footer>
</body>
```

## Questions and answers
1. **What is semantic HTML?** — Using elements according to their meaning and role.
2. **What is the purpose of `<main>`?** — It identifies the dominant content of the document.
3. **`section` vs `article`?** — A section groups a thematic part; an article is independently distributable/self-contained content.
4. **What is `<nav>` used for?** — A section containing major navigation links.
5. **Why prefer semantic elements to generic `<div>` elements?** — They communicate structure and meaning to browsers, assistive technologies, and developers.

## Exercises
1. Convert a page made entirely of `div` elements into semantic structure.
2. Add a labelled navigation region and a main content region.
3. Decide whether three sample content blocks are best represented by `article`, `section`, or `aside`, and explain why.
