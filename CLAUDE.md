# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Shopping list web app — single-page, no build tools, runs directly in the browser. Korean UI.

## Build & Run

No build step required. Open `index.html` in a browser:
```
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

## Architecture

- **Single-file app**: All HTML, CSS, and JS live in `index.html`
- **Persistence**: `localStorage` with key `shopping-list`, stored as JSON array of `{ name, checked }` objects
- **No dependencies**: Vanilla HTML/CSS/JS, no frameworks or libraries
