# 01 DOM Events

This phase shows early frontend programming after moving behavior out of inline
HTML attributes.

There is still no npm, no backend, no build tool, no module system, and no
framework. The browser loads `index.html`, builds the DOM, and then JavaScript
uses browser APIs to find elements, listen for events, and update what appears
on the page.

## Run It

Open `index.html` directly in a browser.

No install step is needed.

You can also serve the repo with Python's tiny static file server:

```bash
python3 -m http.server 8000
```

Run that command from the repo root. The repo root becomes the server's public
folder, so browser URL paths map to files inside this folder. Then open:

```text
http://localhost:8000/01-dom-events/
```

This is optional for this phase. A static server only delivers existing files,
such as HTML, CSS, JavaScript, and images. It does not run the app logic. The
browser is still the thing that parses the HTML, applies the CSS, and runs the
JavaScript.

If you open `http://localhost:8000/` and see a "Directory listing for /" page,
that is Python's default file browser for the folder being served. Visit
`/01-dom-events/` to load this phase's `index.html` page.

If you are new to DOM events, read `EXPLANATION.md` after opening the page. It
walks through the exact files and ideas in beginner terms.

## What To Notice

- The HTML has no inline `onclick` attributes.
- JavaScript finds elements with `document.querySelector`.
- JavaScript connects behavior with `addEventListener`.
- The form submit event is stopped with `event.preventDefault`.
- New list items are created manually with `document.createElement`.
- The page updates by changing text, classes, and child elements in the DOM.

## Mental Model

At this stage, the page is a tree of DOM nodes. JavaScript acts like a small
controller that finds nodes, listens for user events, and manually changes the
tree when state changes.

## What This Solves Compared With Phase 00

Phase 00 attached JavaScript directly to HTML with inline `onclick` attributes.
That worked for tiny examples, but it mixed page structure and behavior.

This phase separates those roles:

- HTML describes the interface.
- CSS describes the appearance.
- JavaScript wires up behavior after the page exists.

## New Complexity Introduced

Separating behavior from markup is cleaner, but now the JavaScript must keep
track of more moving parts:

- which elements it needs to find
- which events it needs to listen for
- which DOM nodes need to change after each interaction
- which pieces of visible UI should stay in sync

Even a small task list has repeated manual DOM updates. That friction is part of
what later motivated helper libraries and eventually UI frameworks.

## Pain That Leads To The Next Phase

Direct DOM APIs are powerful, but they can feel verbose. Historically, browsers
also disagreed on details of selection, events, effects, and network requests.

The next phase introduces jQuery to show why a small helper library became so
popular in the browser era.
