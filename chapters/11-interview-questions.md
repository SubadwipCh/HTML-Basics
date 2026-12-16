# Chapter 11 — HTML Interview Questions and Revision

## Core interview questions

1. **What is HTML?** — A markup language for structuring web content.
2. **What is the difference between HTML and HTML5?** — HTML5 commonly refers to modern HTML capabilities such as semantic elements, native media, and improved forms; HTML evolves as a living standard.
3. **What is an element?** — A node in the document, typically represented by tags and content.
4. **What are attributes?** — Additional settings or information placed in an element's start tag.
5. **What are void elements?** — Elements that cannot contain children and have no end tag, such as `img`, `input`, and `br`.
6. **What is semantic markup?** — Markup that conveys the meaning/role of content.
7. **What is the difference between `div` and `span`?** — Both are generic containers; `div` is flow content and `span` is phrasing content.
8. **What is the difference between `id` and `class`?** — `id` should be unique in a document; classes are reusable.
9. **What is the purpose of `alt`?** — It supplies a text alternative for an image.
10. **What is the difference between `href` and `src`?** — `href` specifies a linked resource/destination; `src` embeds a resource.
11. **What is the purpose of `label`?** — It names a form control.
12. **What is the difference between checkbox and radio?** — Checkboxes allow independent selections; radio buttons in a group allow one selection.
13. **What does `required` mean?** — A value must be provided before native form submission can proceed.
14. **What is the purpose of `thead` and `tbody`?** — They group table header and body rows.
15. **Why use `lang`?** — To declare the language of the document or element.
16. **What is an iframe?** — An embedded browsing context.
17. **What does the viewport meta tag do?** — Helps pages use the device's viewport dimensions.
18. **What is the DOM?** — The object model representing a document as a tree of nodes.
19. **Is HTML case-sensitive?** — HTML tag and attribute names are ASCII case-insensitive, but lowercase is the convention.
20. **How do HTML, CSS, and JavaScript work together?** — HTML structures, CSS styles, and JavaScript adds behaviour.

## Short revision test
1. Write the minimal valid HTML document skeleton.
2. Name four semantic elements.
3. Explain why every informative image needs suitable alternative text.
4. Create a form with a labelled email input and submit button.
5. Create a table with a caption and row/column headers.

## Suggested answers
1. Include doctype, `html`, `head`, charset, title, and `body`.
2. Examples: `main`, `nav`, `article`, `footer`.
3. Alternative text communicates the image's relevant information when it cannot be seen.
4. Use `<label for="email">`, `<input id="email" name="email" type="email">`, and a submit button.
5. Use `caption`, `thead`, `tbody`, `th`, and `td` appropriately.
