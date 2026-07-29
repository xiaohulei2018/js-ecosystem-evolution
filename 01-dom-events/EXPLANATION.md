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

## 1. The DOM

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

## 2. HTML Describes The Interface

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

## 3. Finding Elements With `querySelector`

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

## 4. Listening For A Form Submit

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

## 5. Why `preventDefault` Is Needed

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

## 6. Reading Input Values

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

## 7. Creating DOM Elements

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

## 8. Listening For Clicks On The List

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

## 9. Changing Classes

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

## 10. Updating Text In The DOM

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

## 11. Removing Elements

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

## 12. The Tradeoff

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
