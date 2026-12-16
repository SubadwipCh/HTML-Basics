# Chapter 07 — Forms and Input Types

## Learning objectives
Build accessible forms and understand common controls, labels, validation, and submission.

## Theory
A `<form>` groups controls for submitting information. Its `action` identifies the processing URL and `method` commonly uses `get` or `post`.

Common input types include `text`, `email`, `password`, `number`, `date`, `checkbox`, `radio`, `file`, and `submit`. Use `<label>` to give each control an accessible name. The label's `for` value must match the control's `id`.

```html
<form action="/signup" method="post">
  <label for="name">Name</label>
  <input id="name" name="name" type="text" required>
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required>
  <fieldset>
    <legend>Preferred contact</legend>
    <label><input type="radio" name="contact" value="email"> Email</label>
    <label><input type="radio" name="contact" value="phone"> Phone</label>
  </fieldset>
  <button type="submit">Sign up</button>
</form>
```
A control generally needs a `name` to be included in submitted form data. Native validation attributes include `required`, `min`, `max`, `minlength`, `maxlength`, and `pattern`. Client-side validation improves usability but must not replace server-side validation.

## Questions and answers
1. **What is the purpose of `<form>`?** — To group controls and submit user-entered data.
2. **Why is a label important?** — It provides an accessible name and a larger clickable target.
3. **Difference between GET and POST?** — GET places form data in the URL query; POST sends it in the request body.
4. **What does `required` do?** — It makes a value mandatory for native form validation.
5. **Why does an input need `name`?** — The name is used as the key in submitted form data.

## Exercises
1. Create a registration form with name, email, password, and date of birth.
2. Add a radio group and a checkbox.
3. Use `required`, `minlength`, and `type="email"` where appropriate.
