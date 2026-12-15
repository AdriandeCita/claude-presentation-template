---
name: print-export
description: Print / PDF export setup for the HTML slide decks in this project: the @media print stylesheet (one slide per 16:9 landscape page, interactive UI hidden), why each rule exists (Chrome/Firefox differences), and how to check for clipped slides. Use when creating a new deck, adding or changing print styles, or debugging how a deck prints or saves as PDF.
---

# Print / PDF Export

Every deck gets a print stylesheet so "Save as PDF" (Chrome or Firefox) gives **one slide per landscape 16:9 page** with no interactive UI. Append it as the last block of `<style>`:

```css
/* Print / PDF export: one slide per 16:9 landscape page (1080p, matches screen layout), no interactive UI;
   bottom padding shrinks since the nav it reserves room for is hidden */
@page{size:1920px 1080px;margin:0}
@media print{
  html,body{height:auto;overflow:visible;background:var(--slide-bg);
    -webkit-print-color-adjust:exact;print-color-adjust:exact}
  html{transition:none}
  #pb-wrap,#ptip,#nav,#ctr,#btn-theme,.modal,.mb{display:none!important}
  #deck{position:static}
  .slide{display:flex!important;position:relative;inset:auto;
    /* fixed px, not 100vw/100vh: Firefox resolves viewport units in print
       against the page minus its default margins, ignoring @page margin:0 */
    width:1920px;height:1080px;overflow:hidden;padding-bottom:3rem;
    break-after:page;page-break-after:always;break-inside:avoid}
  .slide:last-of-type{break-after:auto;page-break-after:auto}
}
```

Adjust the hide-list selectors to the deck's actual IDs/classes (progress bar, tooltip, nav, counter, theme toggle, modals, modal trigger buttons).

### Why each choice
- **Page size `1920px 1080px`, not A4/Letter.** The 26px base font is tuned for a ~1080p screen. A4 landscape is only ~1123×794 CSS px, so screen-sized content gets clipped. 1600×900 also clipped several slides. A pixel page size keeps print identical to screen; the PDF is 1440×810pt.
- **Fixed `width/height` in px on `.slide`, never `100vw/100vh`.** In print, Firefox computes viewport units from the page minus its default 0.5in margins. Slides then render 96px short on both axes, leaving a band on the right and bottom. Chrome uses the full page, so the bug only shows in Firefox.
- **`display:flex!important` on every slide.** This overrides the screen rule that shows only `.slide.active`. `position:relative; inset:auto` takes slides out of the stacked absolute layout so they flow one after another.
- **`padding-bottom:3rem` (screen: 4rem).** The screen padding leaves room for the fixed nav buttons, which are hidden in print. Getting that space back fixed an overflowing slide.
- **`print-color-adjust:exact`.** Dark backgrounds and section patterns print without the user ticking "Background graphics".
- **`.slide:last-of-type` without a break.** This prevents a trailing blank page. It works only if `#deck` holds nothing but slides; keep modals outside `#deck`.
- **The PDF uses the active theme.** Switch to light before printing a paper-friendly copy.

### Verifying
- In print emulation at a 1920×1080 viewport, check every slide for elements whose `scrollHeight > clientHeight` (in `overflow:hidden` containers) or whose box extends past the slide bottom. Clipped content is silent in a PDF.
- Export from **both Chrome and Firefox**; they differ in how they size the page.
- Reload the tab before exporting: a stale tab prints the old CSS.
