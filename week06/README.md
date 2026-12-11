# Week 6 – React Introduction

> Full instructions are in the task sheet PDF on vUWS. This file is a quick reference.

## Starting the Dev Server

```bash
cd week06
npm install       # only needed once
npm run dev
```

Open http://localhost:5173. Changes appear instantly as you save.

When you are done, press **Ctrl+C** in the terminal to stop the server.

---

## What You're Building

| Task | Description | File |
|------|-------------|------|
| Warm-up | Header component with title prop and navigation links | `src/components/Header.jsx` |
| 1 | UserCard layout — name, email, role | `src/components/UserCard.jsx` |
| 2 | Active/inactive and admin badges | `src/components/UserCard.jsx` |
| 3 | UserList — render a list of UserCards | `src/components/UserList.jsx` |

> This README will be updated with more detail before the practical.

---

## Committing Your Work

Use VS Code's Source Control panel (Ctrl+Shift+G / Cmd+Shift+G):
1. Stage changed files with the **+** icon
2. Enter a commit message and click the tick ✓
3. Click **Sync Changes** to push

Good: `"Week 6 Task 1: UserCard displays name and email"`. Bad: `"update"` or `"done"`.

---

## Before You Submit

- [ ] `Header.jsx` renders the title in an `<h1>` and at least three nav links
- [ ] `UserCard.jsx` displays name, email, and role
- [ ] `UserCard.jsx` shows an Active or Inactive badge based on `isActive`
- [ ] `UserCard.jsx` shows an Admin badge when `role` is `"Administrator"`
- [ ] `UserList.jsx` renders a `UserCard` for each user with a correct `key` prop
- [ ] At least one commit per task visible in history
- [ ] Pushed to GitHub before the deadline

---

*See the task sheet PDF on vUWS for full instructions.*
