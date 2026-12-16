# Chapter 06 — Lists and Tables

## Lists
- `<ul>`: unordered list.
- `<ol>`: ordered list.
- `<li>`: list item.
- `<dl>`, `<dt>`, `<dd>`: description list, term, and description.

```html
<h2>Learning topics</h2>
<ul><li>HTML</li><li>CSS</li><li>JavaScript</li></ul>
<ol><li>Learn the basics</li><li>Practise examples</li><li>Build a project</li></ol>
```

## Tables
Use tables for tabular data, not page layout. Use `<caption>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, and `<td>`. Use `scope="col"` or `scope="row"` to clarify header relationships.

```html
<table>
  <caption>Weekly study hours</caption>
  <thead><tr><th scope="col">Day</th><th scope="col">Hours</th></tr></thead>
  <tbody>
    <tr><th scope="row">Monday</th><td>2</td></tr>
    <tr><th scope="row">Tuesday</th><td>3</td></tr>
  </tbody>
</table>
```

## Questions and answers
1. **Which element creates a bulleted list?** — `<ul>`.
2. **Which element creates a numbered list?** — `<ol>`.
3. **Which element represents a list item?** — `<li>`.
4. **Should tables be used for page layout?** — No; use CSS layout tools.
5. **What is the purpose of `<th>`?** — It marks a table header cell.

## Exercises
1. Create an ordered list of five learning goals.
2. Create a description list of five HTML terms.
3. Build a timetable table with a caption and proper row/column headers.
