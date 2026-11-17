# Plan: Add Projects section to the site

Constraints: only edit docs/index.html and docs/style.css. Do not change the nav, the Skills section or any existing text. After each step, update this file with a one-line note on how it went.

1. In docs/index.html, add an empty <section class="projects"> right after the Skills section, with an <h2> heading "Projects" styled the same way as the Skills heading. Reload to confirm the heading renders.
2. Inside the section, add <div class="project-list"> with one <article class="project-card"> using the existing project-card__title and project-card__description classes, with [TODO: title] and [TODO: description] placeholders. Reload to confirm the card uses the existing styles.
3. Duplicate the card to make three cards in total. Reload to confirm all three render in the grid.
4. Replace the placeholders with this text:
   - "About Me website" – My personal site, built with AI-assisted coding in the Vibe Coding course.
   - "Motivational TikTok profile" – Short-form motivational content I create and analyse in my MSc thesis.
   - "[TODO: third project]" – [TODO: description]
5. Final check: resize the browser to mobile width (cards stack in one column), check that the nav and Skills section are unchanged, then commit.