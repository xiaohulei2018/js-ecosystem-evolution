# Beginner Explanation: `index.html`

This phase keeps the same basic world as phase 00:

- one HTML file
- one browser
- no install step
- no npm
- no build tool
- no framework

The difference is how the JavaScript connects to the page.

In phase 00, the button itself said what JavaScript to run:

```html
<button onclick="sayHello()">Say hello</button>
```

In this phase, the HTML no longer contains JavaScript instructions. The script
finds elements and attaches event listeners from JavaScript instead.

That distinction matters:

```text
DOM = the browser's live object tree for the page
DOM event = something that happens to that tree, such as a click or form submit
```

The browser owns the DOM. Your `index.html` file is source text on disk. After
the browser reads that file, it builds a live page tree in memory. JavaScript
talks to that browser-owned tree through `document`, `querySelector`,
`textContent`, `classList`, and other DOM APIs.

If you know Python, it is reasonable to compare the DOM to an in-memory data
structure. It is not shaped like a dictionary, though. A dictionary is usually
key/value data:

```python
person = {
    "name": "Ada",
    "age": 36
}
```

The DOM is closer to a tree:

```text
document
  html
    body
      main
        h1
        p#status
        ul#task-list
          li.task
            span
            button
```

Each item in that tree is an object with properties such as `textContent`,
`className`, `children`, and `parentElement`.

Changing a normal in-memory data structure changes data. Changing the DOM also
changes data, but the browser uses that data to update the visible page.

Phase 00 already touched the DOM with code like:

```js
document.getElementById("message").textContent = "New text";
```

The new idea in this phase is not "the DOM exists." The new idea is that
JavaScript can listen for DOM events with `addEventListener` and respond without
putting JavaScript function calls directly in the HTML.

## 1. Opening The File Or Serving It Locally

For this phase, you can open `index.html` directly in your browser. That means
the browser reads the file from your computer and the address may start with
`file://`.

You can also use a tiny local static server:

```bash
python3 -m http.server 8000
```

Run that command from the repo root. Then open this address:

```text
http://localhost:8000/01-dom-events/
```

`localhost` means "this same computer." Port `8000` is just the numbered door
where the Python server is listening.

The folder where you run the command becomes the server's public folder. If you
run the command from the repo root, the server can deliver files from this repo.

For example:

```text
http://localhost:8000/README.md
```

maps to:

```text
README.md
```

And:

```text
http://localhost:8000/01-dom-events/
```

maps to:

```text
01-dom-events/index.html
```

That mapping is why people say the server "serves files from the current
folder."

The server does not run the HTML like Python runs a `.py` file. It only reads
the matching file and sends it to the browser when the browser asks for it.

The flow looks like this:

```text
Browser asks for /01-dom-events/
Python finds 01-dom-events/index.html
Python sends the file back
Browser parses the HTML
Browser applies the CSS
Browser runs the JavaScript
```

So the mental model is:

```text
Static server = file delivery
Browser = HTML, CSS, and JavaScript runtime
```

If you open this address:

```text
http://localhost:8000/
```

Python looks for this file in the repo root:

```text
index.html
```

This repo root does not have an `index.html`, so Python shows a generated page
called "Directory listing for /" instead. That page is a simple clickable list
of the files and folders being served.

The default behavior is:

```text
Folder has index.html -> serve that page
Folder has no index.html -> show a directory listing
```

That directory listing is useful while learning locally because you can click
into phase folders. It is not something you would usually expose on a public
production website unless you wanted people to browse files.

This phase does not need a backend server. The local server is just a convenient
way to view local files through an `http://localhost` address. Later browser
features and development tools often expect that shape, so it is useful to see
it early.

The bigger web picture is:

```text
Browser requests a resource
Server responds with a resource
Browser renders or runs what it received
```

A static server keeps that simple:

```text
URL -> existing file
```

A dynamic backend server is different:

```text
URL -> server code runs -> custom response
```

That dynamic backend world comes later. In this chapter, the Python server is
only a small local file-delivery helper.

## 2. The DOM

DOM means Document Object Model.

When the browser reads HTML, it creates an in-memory tree of objects that
represent the page. JavaScript can read and change that tree.

This HTML:

```html
<ul id="task-list">
  <li class="task">
    <span>Open this file in a browser</span>
    <button type="button">Mark done</button>
  </li>
</ul>
```

becomes DOM nodes in the browser:

```text
ul#task-list
  li.task
    span
    button
```

When JavaScript changes those nodes, the visible page changes too.

The DOM is created by the browser after it reads the HTML file. It is not a
separate file you write by hand, and it is not stored back into the `.html` file
when JavaScript changes the page.

Keep these pieces separate:

```text
HTML file = source text on disk
DOM = live page tree inside the browser
DOM APIs = JavaScript tools for reading and changing that tree
```

## 3. HTML Describes The Interface

The task form starts like this:

```html
<form class="task-form" id="task-form">
  <div class="task-input">
    <label for="task-text">New task</label>
    <input id="task-text" name="task-text" type="text">
  </div>
  <button type="submit">Add task</button>
</form>
```

This describes the interface:

- a form
- a label
- a text input
- a submit button

There is no `onsubmit` or `onclick` attribute. The HTML says what exists, not
what JavaScript function should run.

That separation is the main step forward in this phase.

## 4. Finding Elements With `querySelector`

The script begins by finding the page elements it needs:

```js
var taskForm = document.querySelector("#task-form");
var taskInput = document.querySelector("#task-text");
var taskList = document.querySelector("#task-list");
var statusText = document.querySelector("#status");
var summaryText = document.querySelector("#summary-text");
var clearCompletedButton = document.querySelector("#clear-completed");
```

`document` means the current page.

`querySelector` finds the first element that matches a CSS selector.

The `#` means id, so this:

```js
document.querySelector("#task-form")
```

means:

```text
Find the element with id="task-form".
```

This is similar to `getElementById`, but it uses the same selector language you
see in CSS.

## 5. Listening For A Form Submit

This code connects JavaScript to the form:

```js
taskForm.addEventListener("submit", function (event) {
  event.preventDefault();
  ...
});
```

`addEventListener` means:

```text
When this event happens on this element, run this function.
```

Here, the event is `"submit"`. It happens when the user submits the form by
clicking the Add task button or pressing Enter in the input.

The function receives an `event` object. That object contains information about
what just happened.

## 6. Why `preventDefault` Is Needed

Forms have old built-in browser behavior. By default, submitting a form tries to
send the form data and reload or navigate the page.

This example does not have a server to send data to, so the script stops the
default form behavior:

```js
event.preventDefault();
```

That means:

```text
The browser noticed a form submit, but JavaScript is handling it here.
Do not reload the page.
```

This is a common early frontend pattern.

## 7. Reading Input Values

The text input is stored in `taskInput`.

This line reads what the user typed:

```js
var taskText = taskInput.value.trim();
```

`value` is the current text inside the input.

`trim()` removes extra spaces from the beginning and end.

Then the code checks for an empty task:

```js
if (taskText === "") {
  statusText.textContent = "Type a task before adding it.";
  taskInput.focus();
  return;
}
```

`return` exits the function early so no empty task gets added.

## 8. Creating DOM Elements

When the user adds a real task, the script calls:

```js
addTask(taskText);
```

The `addTask` function manually creates the HTML nodes:

```js
var item = document.createElement("li");
var label = document.createElement("span");
var button = document.createElement("button");
```

`createElement` creates a DOM node, but it does not automatically put it on the
page.

The code fills in the pieces:

```js
item.className = "task";
label.textContent = text;
button.type = "button";
button.textContent = "Mark done";
```

Then it attaches the pieces to each other:

```js
item.appendChild(label);
item.appendChild(button);
taskList.appendChild(item);
```

Read that as:

```text
Put the span inside the list item.
Put the button inside the list item.
Put the list item inside the task list.
```

After the final `appendChild`, the new task appears on the page.

## 9. Listening For Clicks On The List

The task buttons are handled with one listener on the whole list:

```js
taskList.addEventListener("click", function (event) {
  if (event.target.tagName !== "BUTTON") {
    return;
  }

  var taskItem = event.target.closest(".task");
  taskItem.classList.toggle("done");
  ...
});
```

The click event starts on the exact thing the user clicked. That exact element
is available as:

```js
event.target
```

If the user clicked somewhere in the list that is not a button, the code exits.

If the user clicked a button, this line finds the nearest parent task:

```js
event.target.closest(".task")
```

That means:

```text
Starting from the clicked button, walk upward until finding an element with
class="task".
```

## 10. Changing Classes

This line toggles whether the task is complete:

```js
taskItem.classList.toggle("done");
```

`classList` lets JavaScript work with CSS classes on an element.

`toggle("done")` means:

```text
If the element does not have class done, add it.
If the element already has class done, remove it.
```

The CSS contains this rule:

```css
.task.done span {
  color: #6b7280;
  text-decoration: line-through;
}
```

So when JavaScript adds the `done` class, CSS changes how the task looks.

This is an important pattern:

```text
JavaScript changes state by changing a class.
CSS decides how that state looks.
```

## 11. Updating Text In The DOM

The page has a summary area:

```html
<p id="summary-text">1 task, 0 complete.</p>
```

The `updateSummary` function keeps this text accurate:

```js
function updateSummary() {
  var totalTasks = taskList.querySelectorAll(".task").length;
  var completedTasks = taskList.querySelectorAll(".done").length;
  var taskWord = totalTasks === 1 ? "task" : "tasks";

  summaryText.textContent =
    totalTasks + " " + taskWord + ", " + completedTasks + " complete.";
}
```

`querySelectorAll` finds all matching elements, not just the first one.

`.length` counts how many were found.

The final line replaces the old summary text with new text.

## 12. Removing Elements

The Clear completed button uses this code:

```js
var completedTasks = taskList.querySelectorAll(".done");

completedTasks.forEach(function (task) {
  task.remove();
});
```

`querySelectorAll(".done")` finds every completed task.

`forEach` runs a function once for each completed task.

`task.remove()` removes that task from the DOM, so it disappears from the page.

## 13. The Tradeoff

This phase is cleaner than inline JavaScript because the HTML does not directly
call JavaScript functions anymore.

But the JavaScript is now responsible for manually keeping the DOM synchronized:

- create this element
- update that text
- toggle this class
- remove those nodes
- remember to refresh the summary

For small pages, this is fine. As interfaces grow, direct DOM code can become
repetitive and easy to get out of sync.

That is the pain that later tools try to reduce.
