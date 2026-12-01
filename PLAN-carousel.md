# Plan: Add a header (hero) carousel to the Home page

Constraints carried over from `AGENTS.md`:
- Edit only `docs/index.html`, `docs/style.css` (and, if JS is approved, one new `docs/carousel.js`).
- Keep the shared nav, Skills and Projects sections untouched; no invented text (use `[TODO: ...]` placeholders).
- CSS: British spelling (`colour-*`), custom properties in `:root`, no hex outside `:root`, BEM class names, 2-space indent, section comment before every CSS block.
- No inline styles / `<style>` tags, no libraries, no external fonts.
- Open question: `AGENTS.md` forbids JavaScript. This plan assumes the no-JS rule is either (a) waived for a vanilla `carousel.js`, or (b) replaced by a CSS-only variant. Decide before Step 3.

Target: hero carousel on `docs/index.html` only, above `<h1 class="page__title">Hello, I'm Miky</h1>`, using placeholder slides.

## Steps

1. Decide JS policy (gate). Choose vanilla-JS carousel vs. CSS-only (scroll-snap + radio inputs). If JS: amend `AGENTS.md` "Do not add JavaScript" line to "No frameworks/libraries; vanilla JS only in `docs/*.js`". If CSS-only: skip Step 6 and rely on Step 5 CSS. Note decision here before coding.
2. Define slide data contract (placeholders). Each slide: eyebrow/label `[TODO]`, heading `[TODO]`, body `[TODO]`, CTA link `[TODO]`, image `[TODO: image path]`. Keep all copy as placeholders; do not invent text. Confirm count (suggest 3 slides).
3. Add carousel markup to `docs/index.html`. Insert `<section class="hero-carousel" aria-roledescription="carousel" aria-label="[TODO]">` as first child of `<main class="page">`, before the title. Include: viewport `.hero-carousel__viewport`, track `.hero-carousel__track`, slides `.hero-carousel__slide` with `role="group" aria-roledescription="slide" aria-label="N of M"`, prev/next buttons, indicator list. Add `loading="lazy"` images with `alt="[TODO]"`. No inline styles.
4. Add base CSS in `docs/style.css`. New section `/* Hero carousel */`: responsive aspect ratio (e.g. 16/9), overflow hidden viewport, flex track, slide `flex: 0 0 100%`, object-fit cover images, button + dot styles using `var(--colour-*)`. Add any new tokens to `:root` (e.g. `--colour-carousel-overlay`) — no hex outside `:root`. Mobile-first; no fixed heights that break on small screens.
5. Add motion + accessibility CSS. Transition on track transform; `@media (prefers-reduced-motion: reduce)` disables autoplay/animation; focus-visible outlines on controls; high-contrast-friendly indicators. Ensure buttons are ≥44px tap targets.
6. Implement vanilla JS in new `docs/carousel.js` (only if Step 1 approved). Responsibilities: init from DOM, next/prev, dots, autoplay with pause on hover/focus/visibilitychange, keyboard (ArrowLeft/ArrowRight, Home/End), touch swipe (pointer events), ARIA live region updates, no global leaks. Guard with `if (!carousel) return`. Link via `<script src="carousel.js" defer></script>` before `</body>`. No external deps.
7. Verify in browser. Open `docs/index.html` directly; test prev/next, dots, autoplay pause, keyboard, swipe on touch emulation, reduced-motion, and that nav/Skills/Projects unchanged. Check console for errors.
8. Update this plan with one-line outcome notes per step (mirror `PLAN.md` convention) and commit.

## Risks / open questions
- JS conflict with `AGENTS.md` (resolve in Step 1).
- No build/test harness: manual verification only.
- Shared nav is duplicated; if carousel is later wanted on other pages, markup must be copied (keep in sync).
- Image assets: need real images or placeholder paths; ask user for assets rather than inventing.
- Autoplay accessibility: pause on hover/focus and respect `prefers-reduced-motion`.

## Files changed (expected)
- `docs/index.html`
- `docs/style.css`
- `docs/carousel.js` (new, pending Step 1)
- `AGENTS.md` (only if JS approved)
- `PLAN-carousel.md` (this file)