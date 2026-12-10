# Week 5 – Fetch & Async/Await

> Full instructions are in the task sheet PDF on ultra. This file is a quick reference.

No build step required. Open `index.html` directly in your browser.

---

## What You're Building

| Task | Description | Function |
|------|-------------|----------|
| 1 | Fetch products from the dummyjson API | `fetchProducts()` |
| 2 | Render each product as a card in the page | `displayProducts()` |
| 3 | Wire fetch and display together on page load | `loadProducts()` |
| 4 | Show and hide a loading indicator | `showLoading()` / `hideLoading()` |
| 5 | Handle network errors gracefully | `try/catch` in `loadProducts()` |
| Extension | Fetch and display dog images from the Dog CEO API | add to `script.js` |

Work through the tasks in order — each one builds on the previous.

---

## Provided Files

| File | Notes |
|------|-------|
| `index.html` | Page structure and element IDs — **do not modify** |
| `style.css` | Styling — **do not modify** |

All your work goes in `script.js`.

---

## Committing Your Work

Use VS Code's Source Control panel (Ctrl+Shift+G / Cmd+Shift+G):
1. Stage changed files with the **+** icon
2. Enter a commit message and click the tick ✓
3. Click **Sync Changes** to push

Good: `"Week 5 Task 2: render product cards with displayProducts"`. Bad: `"update"` or `"done"`.

---

## Before You Submit

- [ ] `fetchProducts()` calls the dummyjson `/products` endpoint and returns an array
- [ ] `displayProducts()` renders a `.product-card` for each product inside `#product-list`
- [ ] `displayProducts()` clears existing cards before rendering (no duplicates on repeat calls)
- [ ] `loadProducts()` calls `fetchProducts()` and passes the result to `displayProducts()`
- [ ] Loading indicator is shown before the fetch and hidden after
- [ ] A network error shows the `#error` element with a user-friendly message (not the raw error object)
- [ ] At least one commit per task visible in history
- [ ] Pushed to GitHub before the deadline

---

*See the task sheet PDF on ultra for full instructions.*
