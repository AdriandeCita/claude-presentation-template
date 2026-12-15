---
name: deck-scaffold
description: Start or restructure an HTML slide deck in this project's style. Covers the bundled template.html (a working shell with theme variables, dark/light toggle, navigation, keyboard and swipe, progress bar with tooltip, counter, modal open/close, print CSS and sample slides), plus the rules for nav buttons, keyboard handling and progress indicators. Use when creating a new deck, or when changing navigation, keyboard, touch, progress, counter or theme behaviour in an existing one.
---

# Deck scaffold

## Starting a new deck
Copy `template.html` (next to this file) to the new deck's location and build from it. It is a working deck taken from `presentation.html`, verified in Chrome: navigation, keyboard, modal guard, theme toggle, and print (one 1920×1080 page per slide, nothing cut off). It contains:
- theme variables for dark and light (`:root` and `html[data-theme=light]`); all colours go through them, so never hardcode a colour
- the base component CSS: hook, bullets, 2×2 quad, table, big statement, two-col, steps, takeaways, callout, footnote (when to use each is in `CLAUDE.md`)
- the shell: progress bar, `#deck`, nav, counter, theme toggle, one card modal
- the print block (see the `print-export` skill) and one sample section pattern (see the `deck-patterns` skill)
- four sample slides: hook, bullets with a modal button, big statement, Q&A

Replace `DECK TITLE` and the sample slides. Keep `#deck` holding slides only: modals go after it, because print relies on that. Give slides IDs (`s0`, `s1`, …) so patterns can target them by section.

## Shell architecture
- **State:** only `cur` (0-based index) and `total`. All UI derives from them.
- **One `goTo(n)`** handles every navigation path (buttons, keys, swipe, bar click). It no-ops outside `0..total-1`, so callers never check bounds.
- **One `updateUI()`**, called by `goTo`, syncs the progress bar, counter and button dimming. Add any per-slide state there, not in the callers.
- **Theme:** an inline `<script>` in `<head>` sets `data-theme` from `localStorage['deck-theme']` before first paint, so there is no flash. `toggleTheme()` flips it and saves it; the `◐` button (top-right, faint until hovered) and the `T` key call it.
- Inputs are deliberately redundant (buttons, keys, swipe, bar click): different users default to different input methods.

## Navigation buttons
- Prev/Next as a fixed pair at the bottom-left, always visible regardless of slide content.
- Arrow symbols (`←` / `→`), not text; same size and shape; grouped horizontally with a small gap.
- At the boundaries the template dims them (`.dim`: low opacity, no pointer events); `goTo()` no-ops anyway.

## Keyboard
All keys call `goTo(n)`:

| Action | Keys |
|---|---|
| Next slide | `ArrowRight`, `ArrowDown`, `Space`, `PageDown` |
| Prev slide | `ArrowLeft`, `ArrowUp`, `PageUp` |
| First / last slide | `Home` / `End` |
| Close modal | `Escape` |
| Toggle theme | `T` |

Guards, in this order, inside the single `keydown` handler:
1. If `e.target` is `INPUT` or `TEXTAREA`, return (don't hijack typing).
2. If a modal is open, handle only `Escape`; ignore navigation keys.
3. Otherwise handle the key and call `e.preventDefault()` so the browser doesn't scroll.

Detect an open modal with `document.querySelector('.modal[style*="flex"]')` instead of keeping a boolean flag.

## Touch / swipe
Record the X position on `touchstart` and compare it on `touchend`. A 50px threshold keeps taps from triggering. Swipe left → next, swipe right → prev, like turning a page.

## Progress indicators
Three independent indicators, because they serve different needs:

| Indicator | What it communicates |
|---|---|
| Top progress bar | A sense of "how far through" without reading a number |
| Hover tooltip on the bar | Exact position on demand, without cluttering the screen |
| Slide counter (bottom-right) | Exact position for reference, low contrast |

- **Bar:** `width = (cur + 1) / total * 100 + '%'`. Count from 1 so slide 1 shows some progress. Clicking it seeks: `goTo(Math.floor(e.clientX / bar.offsetWidth * total))`. The fill animates (`width .4s ease`) so jumps look intentional. It grows on hover (4px → 7px) to invite clicking.
- **Tooltip:** follows the mouse X on `mousemove`, hides on `mouseleave`. Shows `N / Total` only.
- **Counter:** fixed bottom-right, small, muted.
- Use `font-variant-numeric: tabular-nums` on the tooltip and counter so digits don't shift.
