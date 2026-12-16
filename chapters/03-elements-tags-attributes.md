# Chapter 03 — Elements, Tags and Attributes

## Learning objectives
Identify elements, opening and closing tags, void elements, nesting, and attributes.

## Theory
An HTML **element** is the complete construct, for example `<p>Hello</p>`. Tags mark its boundaries. Most elements have a start tag and an end tag. Some elements are **void elements** and cannot contain content or have end tags, such as `img`, `br`, `hr`, `meta`, `input`, and `link`.

Attributes are written in the start tag and provide additional information:
```html
<a href="https://example.com" target="_blank" rel="noopener">Visit example</a>
```
Here, `href`, `target`, and `rel` are attributes. Quote attribute values. Boolean attributes, such as `required` and `disabled`, are true when present.

Elements should be properly nested:
```html
<p>This is <strong>important</strong>.</p>
```

## Global attributes
Common global attributes include `id`, `class`, `title`, `lang`, `hidden`, and `data-*`. An `id` should be unique within a document; a `class` can be reused.

## Questions and answers
1. **Tag vs element?** — A tag is markup; an element is the complete node/construct.
2. **What is a void element?** — An element that cannot contain child content and has no end tag.
3. **Give three void elements.** — `img`, `br`, and `input`.
4. **What is an attribute?** — A name/value or boolean setting that configures an element.
5. **Difference between `id` and `class`?** — An `id` identifies one element uniquely; a class can be shared by many elements.

## Exercises
1. Create a paragraph with one bold phrase and one emphasized phrase.
2. Add `id="intro"` and `class="note"` to suitable elements.
3. Create an image element with `src` and meaningful `alt` text.
