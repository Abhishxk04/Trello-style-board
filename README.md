# Flowboard

A lightweight Trello-style Kanban board built with plain HTML, CSS, and JavaScript.

## Features
- Boards with editable names
- Custom lists and task cards
- Native drag-and-drop between lists
- Search, labels, descriptions, due dates, edit/delete
- Automatic persistence in browser `localStorage`
- Bonus: board summary with counts, overdue tasks, priorities and risks
- Optional Gemini 2.5 Flash narrative summary (bring your own API key)

## Run locally
Open `index.html` in a browser. No build step or dependencies.

## Deploy free (no credit card required)
**Netlify Drop:** Open https://app.netlify.com/drop, sign in or create a free Netlify account, then drag the `flowboard` folder (or its ZIP contents) onto the page. Netlify will publish a URL.

**Cloudflare Pages:** Create a Pages project using Direct Upload and upload the extracted folder. No build command is needed; set the output directory to `/`.

## Persistence and AI
Cards/lists/board name are saved in the current browser's local storage. This is a single-user demo: data does not sync across devices or users. The optional Gemini API key is also stored locally in this browser; for a production multi-user app, proxy AI requests through a backend and use a database/authentication.
