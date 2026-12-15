---
name: deck-patterns
description: Subtle per-section CSS background patterns for this project's HTML slide decks. Covers how to apply them by slide ID, alpha and tile-size calibration, theme-aware --pat colour variables, proven snippets, and a bundled catalogue of 100+ css-pattern.com patterns (patterns.html). Use when adding sections to a deck, choosing or changing slide backgrounds, or when a deck looks flat or patterns look too strong.
---

# Deck background patterns

Give each section of the deck its own subtle CSS gradient pattern, so slide groups look distinct without changing the colour scheme. A single plain background makes the sections indistinguishable; patterns add life without competing with the content.

## Rules
- **Apply by slide ID** (`#s1,#s2,…{…}`) and set **only `background-image`** (+ `background-size`). The ID selector beats the `.slide` class rule, so the image layer is replaced while `background-color` from `.slide` stays.
- **Colour through theme variables, never hardcoded `rgba`:** `var(--pat)` for the main layer and `var(--pat-b)` for a stronger accent layer. Both are defined per theme:
  ```css
  :root{ --pat:rgba(147,197,253,.02); --pat-b:rgba(147,197,253,.03) }
  html[data-theme=light]{ --pat:rgba(37,99,235,.025); --pat-b:rgba(37,99,235,.04) }
  ```
- **Alpha .02–.03 (dark theme).** There are three brightness tiers: saturated accent highlights, mid-brightness body text, and the dark background. A pattern with more alpha competes with both upper tiers at once; `.04` is already too strong. Judge by eye: the pattern should be felt, not read. The light theme needs a little more alpha (values above).
- **Tile size 100–150px**, so figures read at a similar scale across sections. Smaller tiles look granular and clash with larger patterns on neighbouring sections.
- **No pattern** on the opening hook slide or the closing slides (demo, Q&A, takeaways). A clean background marks the transition.
- **Choose by what the pattern suggests** for that section's topic. Don't assign meanings in advance.
- Keep all pattern rules together at the end of the main CSS, one comment per section naming the pattern and the section.
- **Attribution (MIT License):** the patterns are by Temani Afif (css-pattern.com). Keep this line above the pattern rules in every deck:
  `/* Slide background patterns: adapted from CSS Pattern by Temani Afif (https://css-pattern.com), MIT License, (c) 2022 Temani Afif */`
  The full license text is in `LICENSE-css-pattern.txt`; keep it next to `patterns.html` wherever the catalogue is copied.

## Catalogue
`patterns.html` (next to this file) holds 100+ patterns from css-pattern.com by Temani Afif, with IDs g1–g120+. Open it in a browser to browse. To use one, copy its gradients, swap the colours for `var(--pat)` / `var(--pat-b)`, and scale `background-size` to 100–150px.

## Proven snippets
**Rotated squares (g37, 120px):**
```css
#s1,#s2{
  background-image:
    conic-gradient(from 116.56deg at calc(100%/3) 0,#0000 90deg,var(--pat) 0),
    conic-gradient(from -63.44deg at calc(200%/3) 100%,#0000 90deg,var(--pat) 0);
  background-size:120px 120px
}
```
**Blueprint / graph paper (100px large + 20px small grid):**
```css
#s8,#s9{
  background-image:
    conic-gradient(from 90deg at 2px 2px,#0000 90deg,var(--pat-b) 0),
    conic-gradient(from 90deg at 1px 1px,#0000 90deg,var(--pat) 0);
  background-size:100px 100px,20px 20px
}
```
**Loop circles (g36, 150px):**
```css
#s6,#s7{
  background-image:
    radial-gradient(150px at 100% 0,   #0000 15%,var(--pat) 16% 32%,#0000 33%),
    radial-gradient(150px at 0    0,   #0000 15%,var(--pat) 16% 32%,#0000 33%),
    radial-gradient(150px at 0  100%,  #0000 15%,var(--pat) 16% 32%,#0000 33%),
    radial-gradient(150px at 100% 100%,#0000 15%,var(--pat) 16% 32%,#0000 33%);
  background-size:150px 150px
}
```
