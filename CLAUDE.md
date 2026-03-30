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
- **Persistence**: Supabase (PostgreSQL) — `shopping_items` table with columns: `id`, `name`, `checked`, `created_at`
- **Backend**: Supabase project `fuaxuhgnvccfjkspqhhx` (ap-northeast-2 region)
- **Dependencies**: `@supabase/supabase-js` v2 via CDN
