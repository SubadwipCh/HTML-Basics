# Chapter 01 — Introduction to HTML

## Learning objectives
- Explain what HTML is and what it does.
- Distinguish HTML from CSS and JavaScript.
- Understand elements, tags, and attributes.

## Theory
**HTML (HyperText Markup Language)** is the standard markup language used to describe the structure and meaning of content on web pages. A browser reads HTML and builds a document structure called the DOM (Document Object Model).

- **HyperText** means text that can link to other resources.
- **Markup** means annotations (elements) that describe content.
- **Language** means a defined syntax browsers understand.

HTML is not a programming language: it does not provide general-purpose control flow or computation. CSS is used for visual styling; JavaScript is used for dynamic behaviour.

## First example
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, web!</h1>
    <p>This is my first HTML page.</p>
  </body>
</html>
```

Save this as `index.html` and open it in a browser.

## Key terms
- **Browser:** software that requests and displays web resources.
- **Element:** a node in an HTML document, often made from a start tag, content, and end tag.
- **Tag:** markup such as `<p>` or `</p>`.
- **Attribute:** extra information in a start tag, such as `lang="en"`.
- **DOM:** the browser's structured representation of the document.

## Questions and answers
1. **What is HTML?** — A markup language used to structure and describe web content.
2. **Is HTML a programming language?** — No. It is a markup language.
3. **What are the roles of HTML, CSS, and JavaScript?** — HTML structures content, CSS styles it, and JavaScript adds behaviour.
4. **What is a web browser?** — An application that retrieves and renders web resources.
5. **What does DOM stand for?** — Document Object Model.

## Exercises
1. Create `index.html` with a heading containing your name and a paragraph describing your learning goal.
2. Add a meaningful page title.
3. Explain in your own words why HTML is called a markup language.
