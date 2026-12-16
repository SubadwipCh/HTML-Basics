# Chapter 02 — HTML Document Structure

## Learning objectives
Understand the standard HTML page skeleton and the purpose of its main sections.

## Theory
A modern HTML document normally contains:
- `<!doctype html>`: tells the browser to use standards mode.
- `<html lang="en">`: root element; `lang` identifies the document language.
- `<head>`: metadata and resource references that are not ordinary page content.
- `<meta charset="UTF-8">`: declares the character encoding.
- `<meta name="viewport" content="width=device-width, initial-scale=1">`: helps pages adapt to device viewport width.
- `<title>`: title shown in the browser tab and commonly used for bookmarks/search results.
- `<body>`: content displayed in the page.

## Example
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>About Me</title>
</head>
<body>
  <header><h1>About Me</h1></header>
  <main><p>I am learning to build web pages.</p></main>
</body>
</html>
```

## Questions and answers
1. **What is the purpose of `<!doctype html>`?** — It triggers standards mode in modern browsers.
2. **What belongs in `<head>`?** — Metadata, title, links to stylesheets, scripts and other resource information.
3. **What belongs in `<body>`?** — The page's visible/interactive content.
4. **Why set `lang` on `<html>`?** — It helps assistive technologies and language-aware tools identify the page language.
5. **What does the viewport meta tag do?** — It helps the layout use the device's viewport width on mobile devices.

## Exercises
1. Build a valid HTML skeleton for a personal profile.
2. Change the page language to English (`en`) and add a descriptive title.
3. Add a header, main section, and footer inside the body.
