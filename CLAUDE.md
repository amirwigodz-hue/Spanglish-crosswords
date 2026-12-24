# CLAUDE.md — Crossword Website Workflow & Rules

Follow these rules whenever asked to create one or more new crossword puzzles.

## 1. Repo Inspection & Naming
- Before making changes, locate the crossword generator script, the CSV vocabulary file, the latest crossword HTML file, the active pagination page, and `sitemap.xml`.
- Follow the existing file-naming convention across the repository.

## 2. Puzzle Generation & CSV Tracking
- Always run the existing generator script with the CSV vocabulary file to produce new grids.
- When generating multiple crosswords, run them **one at a time in order**.
- After each puzzle is generated, update the CSV vocabulary file to mark the words used in that grid, matching the exact existing column and format.
- **Do NOT** manually invent grids, rewrite the generator script's core logic, or alter unrelated rows in the CSV.
- Verify that every intersection is valid and that the generated output matches the exact data structure expected by the site's JavaScript.

## 3. Puzzle Page Template (Strict Preservation)
- Copy the latest existing crossword HTML file as the exact template for each new puzzle page.
- Preserve 100% of the existing HTML structure, CSS, responsive/mobile layout, JavaScript logic (validation, auto-progression, etc.), `<head>`/analytics/AdSense tags, headers, footers, and buttons.
- **Do NOT** refactor, restyle, rename classes, or clean up existing code.
- Keyboard arrow navigation (`ArrowUp`/`ArrowDown`/`ArrowLeft`/`ArrowRight`, via `moveByArrowKey` in the grid's `keydown` handler) is part of the standard crossword JS behavior. It skips non-playable cells, stops at grid edges, and updates the active word/direction. Keep it intact when copying the template.
- **ONLY update:**
  - The puzzle data object/array
  - `<title>`, meta description, and `<h1>` heading
  - Previous / Next puzzle navigation links

## 4. Grid-to-Grid Navigation
- Update the previous last crossword's **"Next"** button to link to the first newly created crossword.
- Chain **"Previous"** and **"Next"** buttons sequentially across all new crosswords.
- On the new final crossword, handle the **"Next"** button the exact same way the previous last crossword handled being the end of the sequence.
- Keep "Home" / "Back to Menu" buttons consistent with existing pages. Crossword pages use a "Back to Crosswords" button that points to the listing page containing that crossword (`crossword-menu-1.html` for 1–8, `crossword-menu-2.html` for 9–16, etc.), never to `index.html`.

## 5. Pagination (8 Crosswords per Page)
- `index.html` is the **landing page** (Crosswords / Flashcards buttons, About, Feedback) and holds NO crossword cards. Crossword listing pages are `crossword-menu-1.html` (1–8), `crossword-menu-2.html` (9–16), `crossword-menu-3.html` (17–24), and so on: `crossword-menu-<n>.html`, where `n = ((first_crossword_number - 1) / 8) + 1`. `index.html` is the only file with "index" in its name.
- Each menu/index pagination page holds **8 crosswords** (e.g., 1–8, 9–16, 17–24).
- Add new crossword cards/links to the current pagination page using the exact existing card markup, classes, and ordering.
- When a new crossword starts a new group of 8 (e.g., 17, 25, 33):
  1. Duplicate the previous pagination page as the template and replace its cards with the new crossword(s).
  2. Add/activate a **"Next Page"** button on the previous pagination page linking to the new one, matching existing pagination button styles.
  3. Wire the **"Previous Page"** button on the new pagination page back to the previous page.

## 6. Sitemap & Output Summary
- Add all newly created crossword URLs (and any new pagination page URLs) to `sitemap.xml` (which also lists the `crossword-menu-<n>.html` pages and `flashcards.html`).
- In your final response:
  - Show a brief text preview of each generated grid and its word list.
  - List every file created or modified.
  - Confirm that the generator script was left untouched and only the newly used words were updated in the CSV.
