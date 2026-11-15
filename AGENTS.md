# Table Topics - Agent Instructions

## Overview

Simple static website hosted on GitHub Pages for Toastmaster table topics flip cards. No build system, no tests, no linting. Data persists via browser localStorage and JSON export/import.

## Key Facts

- **No build step**: Files are served directly from Git repo
- **No test suite**: Pure frontend with vanilla JS/CSS
- **Data persistence**: Cards saved to `localStorage` in browser session; also supports JSON import/export
- **GitHub Pages deployment**: Push to main branch deploys automatically (no separate deploy workflow)

## Commands

There are no build, test, or lint commands. To verify changes:

```bash
# Open locally
open index.html  # or use your preferred local server if needed

# Check for syntax errors in HTML/CSS/JS files manually
```

## Architecture Notes

- All cards stored as items in a JSON array persisted to browser localStorage
- Flip cards have draggable/resizable positioning
- Title cards are non-flippable reference cards
- Randomizer outputs numbers for card selection

## Common Pitfalls

- Don't expect npm scripts or build commands - they don't exist
- Data is client-side only; no backend or database
- Changes require manual HTML/CSS/JS edits in source files
- localStorage data persists per-browser, not server-side
