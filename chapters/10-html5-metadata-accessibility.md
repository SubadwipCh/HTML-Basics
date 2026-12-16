# Chapter 10 — HTML5, Metadata and Accessibility Foundations

## HTML5 overview
HTML is maintained as a living standard. Modern HTML includes semantic elements, native multimedia, richer forms, and APIs that browsers implement to varying degrees. Avoid relying on outdated presentational elements such as `<font>` or `<center>`; use CSS for presentation.

## Metadata and resources
```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Beginner notes for learning HTML.">
  <title>HTML Learning Notes</title>
  <link rel="icon" href="favicon.ico">
  <link rel="stylesheet" href="styles.css">
</head>
```
Metadata describes the document. A stylesheet is connected with `<link>`. JavaScript can be included with `<script>`; `defer` is useful for external scripts that should execute after parsing.

## Accessibility foundations
- Use semantic elements and a logical heading hierarchy.
- Give informative images meaningful `alt` text.
- Associate form controls with labels.
- Ensure links have descriptive purpose.
- Use table headers for data tables.
- Do not communicate meaning through colour alone.
- Ensure interactive controls can be used with a keyboard.
- Use native HTML controls before adding custom ARIA roles.

## Validation and debugging
Use the browser developer tools and an HTML conformance checker to find invalid nesting, missing attributes, and structural errors. Valid HTML is a foundation, not a guarantee of an accessible or usable page.

## Questions and answers
1. **What is HTML5?** — The commonly used name for the modern generation of HTML features; HTML is now developed as a living standard.
2. **What does the description meta tag do?** — Provides a page summary that search engines may use as a snippet.
3. **What is the purpose of `defer` on a script?** — It defers execution of an external classic script until parsing is complete.
4. **Does valid HTML automatically mean a site is accessible?** — No; accessibility also depends on semantics, content, interaction, and testing.
5. **When should ARIA be used?** — When native HTML semantics do not adequately express a needed role, state, or property; prefer native elements first.

## Exercises
1. Add a description meta tag and favicon link to a page.
2. Test your page with keyboard-only navigation.
3. Check all images and form controls for appropriate accessible text.
