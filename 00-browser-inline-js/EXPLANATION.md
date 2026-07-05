# Beginner Explanation: `index.html`

This is the first step in the repo because it shows the smallest useful version
of browser JavaScript:

- one HTML file
- one browser
- no install step
- no npm
- no build tool
- no framework

The browser opens `index.html`, reads it from top to bottom, builds a visible
page, applies the styles, and runs the JavaScript.

## 1. HTML Is The Page Structure

HTML describes the content and structure of a web page.

HTML is made of elements. Most elements have an opening tag, some content, and a
closing tag:

```html
<p>This is a paragraph.</p>
```

Here:

- `<p>` starts the paragraph.
- `This is a paragraph.` is the content.
- `</p>` ends the paragraph.

Some elements can contain other elements:

```html
<main>
  <h1>Browser Inline JavaScript</h1>
  <p>This page uses the browser as the only runtime.</p>
</main>
```

That means the `h1` and `p` live inside `main`.

Think of HTML as a tree:

```text
html
  head
  body
    main
      h1
      p
      section
```

The browser turns this tree into the page you see.

## 2. The Outer HTML Shape

The file starts like this:

```html
<!doctype html>
<html lang="en">
```

`<!doctype html>` tells the browser: this is a modern HTML document.

`<html lang="en">` is the root element of the page. Everything else goes inside
it. The `lang="en"` part says the page language is English.

Inside `html`, there are two major sections:

```html
<head>
  ...
</head>
<body>
  ...
</body>
```

The simple mental model is:

- `head` contains information for the browser.
- `body` contains content for the user.

## 3. The `head` Section

The `head` is not the main visible page content. It contains setup information:

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>00 Browser Inline JS</title>
  <style>
    ...
  </style>
</head>
```

### `meta charset`

```html
<meta charset="utf-8">
```

This tells the browser how to read text characters in the file. `utf-8` is the
normal modern choice because it supports a wide range of characters.

### `meta viewport`

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

This helps the page display correctly on phones and smaller screens.

Without this, mobile browsers may pretend the page is wider than the actual
screen, which can make the page look zoomed out.

### `title`

```html
<title>00 Browser Inline JS</title>
```

This sets the text shown in the browser tab.

### `style`

```html
<style>
  ...
</style>
```

This contains CSS. CSS controls how the page looks: spacing, colors, borders,
font sizes, and layout.

In later phases, CSS may move into a separate file. In this phase, it stays
inside the HTML file to keep the example self-contained.

## 4. CSS Selectors: `:root`, `body`, `.panel`, `.actions`

CSS is made of rules:

```css
selector {
  property: value;
}
```

The selector chooses what to style. The properties say how it should look.

For example:

```css
button {
  padding: 10px 14px;
}
```

This means: find every `button` element and give it padding.

### Element Selectors

Some selectors target HTML element names directly:

```css
body {
  margin: 0;
}

main {
  max-width: 760px;
}

button {
  cursor: pointer;
}
```

These apply to every matching element.

So `button { ... }` applies to all `<button>` elements.

### Class Selectors

Some selectors start with a dot:

```css
.panel {
  border: 1px solid #d5d8df;
}
```

The dot means this is a class selector.

It applies to HTML elements with a matching `class` attribute:

```html
<section class="panel">
```

So `.panel` in CSS connects to `class="panel"` in HTML.

This is just a naming link. The browser sees:

```text
CSS says: style anything with class panel.
HTML says: this section has class panel.
Result: the section gets those styles.
```

### `:root`

```css
:root {
  color-scheme: light;
  font-family: Arial, Helvetica, sans-serif;
  line-height: 1.5;
  color: #1f2937;
  background: #f6f7f9;
}
```

`:root` means the top-level element of the document. In an HTML page, that is
the `<html>` element.

Styles placed here become page-wide defaults.

In this file, `:root` sets:

- the default font
- the default text color
- the default background color
- the default line height

Many of these values are inherited by elements inside the page. Inheritance
means child elements can receive some style values from their parent.

### `.panel`

```css
.panel {
  border: 1px solid #d5d8df;
  border-radius: 8px;
  background: #ffffff;
  padding: 24px;
  box-shadow: 0 1px 3px rgba(15, 23, 42, 0.08);
}
```

This styles the main demo area:

```html
<section class="panel">
```

It gives that section a border, white background, rounded corners, inner
spacing, and a small shadow.

### `.actions`

```css
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin: 24px 0;
}
```

This styles the area that contains the buttons:

```html
<div class="actions">
  <button onclick="sayHello()">Say hello</button>
  <button onclick="countClick()">Count click</button>
  <button onclick="askName()">Ask for name</button>
  <button onclick="resetPage()">Reset</button>
</div>
```

`display: flex` puts the buttons in a flexible row.

`gap: 12px` creates space between the buttons.

`flex-wrap: wrap` allows buttons to move to the next line if the screen is too
narrow.

### `.result`

```css
.result {
  min-height: 72px;
  border-left: 4px solid #2f6fed;
  background: #f3f7ff;
  padding: 16px;
}
```

This styles the status box:

```html
<div class="result">
  <strong>Status:</strong>
  <p id="message">The page is waiting for inline JavaScript to run.</p>
</div>
```

This area is important because JavaScript changes the text inside it.

## 5. The `body` Section

The `body` contains what the user sees:

```html
<body>
  <main>
    ...
  </main>

  <script>
    ...
  </script>
</body>
```

The visible content is inside `main`.

The JavaScript is inside `script`.

The `script` is placed near the bottom so the browser sees the page elements
first. That means when the JavaScript later looks for `id="message"`, that
element already exists.

## 6. Attributes: `class`, `id`, and `onclick`

HTML elements can have attributes. Attributes add extra information to an
element.

Example:

```html
<p id="message">The page is waiting for inline JavaScript to run.</p>
```

Here, `id="message"` gives this paragraph a unique name.

### `class`

`class` is usually used by CSS:

```html
<section class="panel">
```

This lets CSS style the element with:

```css
.panel {
  ...
}
```

Many elements can share the same class.

### `id`

`id` is a unique identifier:

```html
<p id="message">
```

In this example, JavaScript uses the id to find that exact paragraph:

```js
document.getElementById("message")
```

Use the mental model:

```text
Find the element whose id is message.
```

### `onclick`

`onclick` is an inline event handler:

```html
<button onclick="sayHello()">Say hello</button>
```

It means:

```text
When this button is clicked, run the JavaScript function sayHello().
```

This is the main concept of this phase. The HTML directly names the JavaScript
function to run.

Later phases will show cleaner ways to connect clicks to JavaScript.

## 7. JavaScript In This File

The JavaScript starts here:

```html
<script>
  var clickCount = 0;

  function sayHello() {
    ...
  }
</script>
```

The browser runs JavaScript inside a `<script>` tag.

In this phase, the script is written directly inside the HTML file. This is why
the phase is called "inline JavaScript."

## 8. Variables

```js
var clickCount = 0;
```

A variable stores a value.

Here, `clickCount` starts at `0`.

When the user clicks the "Count click" button, the code changes this value:

```js
clickCount = clickCount + 1;
```

That means:

```text
Take the old clickCount.
Add 1.
Store the result back into clickCount.
```

So if `clickCount` was `0`, it becomes `1`.

If it was `1`, it becomes `2`.

This variable is outside all the functions:

```js
var clickCount = 0;

function countClick() {
  ...
}
```

That makes it global in this simple page. A global variable can be used by all
the functions in this script.

That is convenient at first, but global variables can become messy as programs
grow.

## 9. Functions

A function is a named block of code that can run later.

```js
function sayHello() {
  alert("Hello from browser JavaScript.");
}
```

This creates a function named `sayHello`.

The code inside `{ ... }` does not run immediately just because the function was
created. It runs when something calls the function.

This button calls it:

```html
<button onclick="sayHello()">Say hello</button>
```

The parentheses mean "run the function":

```js
sayHello()
```

## 10. Browser Functions: `alert` and `prompt`

The browser gives JavaScript some built-in abilities.

### `alert`

```js
alert("Hello from browser JavaScript.");
```

`alert` opens a small browser message box.

The text inside quotes is called a string. A string is text data.

### `prompt`

```js
var name = prompt("What is your name?");
```

`prompt` opens a browser box that asks the user to type something.

Whatever the user types gets stored in the `name` variable.

## 11. Finding And Changing Page Elements

This line is the bridge between JavaScript and HTML:

```js
document.getElementById("message").textContent =
  "An inline onclick attribute called a global function.";
```

Read it in pieces.

### `document`

`document` means the current web page.

The browser gives JavaScript access to the page through this `document` object.

### `getElementById`

```js
document.getElementById("message")
```

This finds the HTML element with:

```html
id="message"
```

In this file, that element is:

```html
<p id="message">The page is waiting for inline JavaScript to run.</p>
```

### `textContent`

```js
.textContent = "New text";
```

`textContent` is the text inside an element.

Setting `textContent` changes what the user sees on the page.

So this:

```js
document.getElementById("message").textContent = "Hello";
```

means:

```text
Find the paragraph with id message.
Change its text to Hello.
```

This is one of the core ideas of early JavaScript:

```text
Use JavaScript to find part of the page, then change it.
```

## 12. Conditions: `if` and `else`

The `askName` function contains a decision:

```js
if (name) {
  document.getElementById("message").textContent =
    "Nice to meet you, " + name + ". The browser handled that prompt.";
} else {
  document.getElementById("message").textContent =
    "No name entered. The page state stayed very small and local.";
}
```

This means:

```text
If the user entered a name, show a greeting.
Otherwise, show a fallback message.
```

The `else` block runs when the `if` condition is not true.

## 13. Joining Text With `+`

This line builds a sentence:

```js
"Nice to meet you, " + name + ". The browser handled that prompt."
```

The `+` joins strings together.

If `name` is `"Ada"`, the result becomes:

```text
Nice to meet you, Ada. The browser handled that prompt.
```

## 14. What Happens When You Click Each Button

### Say hello

HTML:

```html
<button onclick="sayHello()">Say hello</button>
```

JavaScript:

```js
function sayHello() {
  alert("Hello from browser JavaScript.");
  document.getElementById("message").textContent =
    "An inline onclick attribute called a global function.";
}
```

What happens:

1. The user clicks the button.
2. The browser runs `sayHello()`.
3. An alert box appears.
4. The status message changes.

### Count click

HTML:

```html
<button onclick="countClick()">Count click</button>
```

JavaScript:

```js
function countClick() {
  clickCount = clickCount + 1;
  document.getElementById("message").textContent =
    "The global clickCount variable is now " + clickCount + ".";
}
```

What happens:

1. The user clicks the button.
2. The browser runs `countClick()`.
3. The global `clickCount` variable increases by 1.
4. The status message shows the new count.

### Ask for name

HTML:

```html
<button onclick="askName()">Ask for name</button>
```

JavaScript:

```js
function askName() {
  var name = prompt("What is your name?");

  if (name) {
    document.getElementById("message").textContent =
      "Nice to meet you, " + name + ". The browser handled that prompt.";
  } else {
    document.getElementById("message").textContent =
      "No name entered. The page state stayed very small and local.";
  }
}
```

What happens:

1. The user clicks the button.
2. The browser runs `askName()`.
3. A prompt asks for a name.
4. If the user enters a name, the page shows a greeting.
5. If not, the page shows the fallback message.

### Reset

HTML:

```html
<button onclick="resetPage()">Reset</button>
```

JavaScript:

```js
function resetPage() {
  clickCount = 0;
  document.getElementById("message").textContent =
    "The page is waiting for inline JavaScript to run.";
}
```

What happens:

1. The user clicks the button.
2. The browser runs `resetPage()`.
3. `clickCount` goes back to `0`.
4. The status message returns to its original text.

## 15. The Big Mental Model

For this first phase, the whole system is:

```text
HTML creates the page.
CSS makes the page look nicer.
JavaScript reacts to user actions.
The browser provides the runtime.
```

There is no server involved after the file is opened.

There is no build step.

There is no package manager.

There is no framework.

This is JavaScript as a small browser scripting language.

## 16. Why This Gets Messy Later

This approach is wonderful for learning because everything is visible in one
file.

But it has limits:

- The HTML and JavaScript are mixed together.
- Each button directly names a global function.
- The `clickCount` variable is global.
- A larger page would have many functions and variables sharing the same space.
- Reusing code across pages would be awkward.

That pain motivates the next phase: connecting JavaScript to the page with DOM
events instead of inline `onclick` attributes.

