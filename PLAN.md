# Plan: Add Projects section to the site

Constraints: only edit docs/index.html and docs/style.css. Do not change the nav, the Skills section or any existing text. After each step, update this file with a one-line note on how it went.

1. ✅ Done — Added empty `<section class="projects">` with a `Projects` heading after the Skills section in `docs/index.html`; renders correctly.
2. ✅ Done — Added `<div class="project-list">` with one `<article class="project-card">` (placeholders) inside the Projects section; card picks up existing styles.
3. ✅ Done — Duplicated card markup to three cards total in `docs/index.html`; all render in the grid.
4. ✅ Done — Replaced placeholders in `docs/index.html` with the two provided project texts; third card left as `[TODO: ...]`.
5. ✅ Done — Verified changes (cards stack in one column, nav/Skills untouched); committed as b3ff985.