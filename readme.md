# Shopping List App

A lightweight, zero-dependency shopping list app built with vanilla HTML, CSS, and JavaScript.

![App screenshot](images/screen.png)

## Features

- **Add items** — type an item and press "Add Item" (or Enter)
- **Edit items** — click an item to load it back into the input field and update it
- **Remove items** — click the × button on any item to delete it (with a confirmation prompt)
- **Clear all** — remove every item at once with "Clear All"
- **Filter** — type in the filter bar to instantly narrow down the list
- **Persistent storage** — items are saved to `localStorage`, so they survive page refreshes

## Getting Started

No build step or server required. Just open `index.html` in a browser:

```bash
# Clone the repo
git clone https://github.com/DevashishJose/Shopping-list.git
cd Shopping-list

# Open in your browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

## Project Structure

```
Shopping_List/
├── index.html     # App markup
├── script.js      # All app logic (DOM, state, localStorage)
├── style.css      # Styles (Poppins font, responsive grid)
└── images/
    ├── note.png   # Header icon
    └── screen.png # App screenshot
```

## Tech Stack

| Layer      | Detail                                      |
|------------|---------------------------------------------|
| HTML5      | Semantic markup                             |
| CSS3       | Flexbox layout, responsive via media query  |
| JavaScript | Vanilla ES6+ (no frameworks or libraries)   |
| Icons      | Font Awesome 6                              |
| Fonts      | Google Fonts — Poppins                      |
| Storage    | Browser `localStorage`                      |

## How It Works

1. **State** is held entirely in `localStorage` — there is no backend.
2. On page load, `displayItems()` reads from storage and renders each item into the `<ul>`.
3. Submitting the form calls `onAddItemSubmit()`, which either adds a new item or (in edit mode) replaces the selected one.
4. `checkUI()` is called after every mutation to show/hide the filter bar and "Clear All" button based on whether the list is empty.
