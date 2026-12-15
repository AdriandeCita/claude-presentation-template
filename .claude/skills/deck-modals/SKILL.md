---
name: deck-modals
description: Detail modals for this project's HTML slide decks. Covers the "explain →" trigger buttons, modal structure and the three ways to close, text-card modals for concepts, large logo-driven diagram modals for setups and architectures (flow.css building blocks, fetching logos as data URIs), and sizing. Use when adding, changing or designing a modal or its trigger button in a deck.
---

# Deck modals

## When to use a modal
- For depth that only part of the audience needs (the curious or technical reader).
- Self-contained: someone who skips it must not miss anything needed for later slides.
- One modal per concept, not one large modal. Each button opens one tightly scoped modal.

## Trigger buttons (`.mb`)
- Only on slides that actually have extra depth. Don't add them everywhere.
- Label with a trailing arrow: `"Explain simply →"`, `"Top-right options today →"`.
- Right-aligned at the end of the slide content (`align-self:flex-end`), with a small top margin.
- Put the call in the `onclick` attribute, `onclick="openModal('m-x')"`, not in a separate listener, so the button-to-modal mapping is readable in the markup.

## Structure (three layers)
```html
<div class="modal" id="m-x" onclick="if(event.target===this)closeModal('m-x')">
  <div class="mi">
    <button class="mx" onclick="closeModal('m-x')">×</button>
    <h2>Title</h2>
    …content…
  </div>
</div>
```
1. **Backdrop `.modal`:** `position:fixed; inset:0; z-index:1000; background:var(--backdrop); backdrop-filter:blur(6px)`, using flexbox to centre the inner box.
2. **Inner box `.mi`:** `position:relative; max-width:720px; max-height:92vh; overflow-y:auto`. Content scrolls inside the modal; the modal doesn't grow.
3. **Close button `.mx`:** a circular `×`, `position:absolute; top:.9rem; right:.9rem`. Its hover uses the accent colour, so it looks like a real button rather than an afterthought.

Place modals after `#deck`, never inside it (print relies on `#deck` holding only slides).

**Always implement all three ways to close:** the `×` button, a click on the backdrop (the `event.target===this` check above), and `Escape` (handled in the global keydown listener; see `deck-scaffold`).

```javascript
function openModal(id)  { document.getElementById(id).style.display = 'flex'; }
function closeModal(id) { document.getElementById(id).style.display = 'none'; }
```
Toggle `display` between `none` and `flex`. The keydown handler finds the open modal with `.modal[style*="flex"]`, so no state flag is needed.

## Choosing the content type
- **Setup / architecture / "how the pieces connect"** → a **diagram modal**. Make it a large visual scheme with real logos, boxes and arrows. Leave out text cards and footnotes; talking points go in the speaker notes (`presentation.md`). The user's words: "drop the detailization text blocks… make the schemes bigger. Visual is everything here."
- **Concepts, comparisons, sequential steps** → a **card modal**.

### Card modals (`.scards` / `.sc2`)
- 2-column grid (`1fr 1fr`, ~0.7rem gap). At 700px wide, 3 columns give each card only ~210px, too narrow for several sentences; 2 columns give ~320px.
- With an odd number of cards, the last one spans the full width (`.scards>.sc2:last-child:nth-child(odd){grid-column:1/-1}`). This also emphasises the punchline.
- Each card: an icon (emoji is fine), a short bold title, a description. Cards force conciseness better than bullet lists.
- Secondary notes inside a card: a second `<p>` with `color:var(--faint)`.

### Diagram modals (`.mi.wide` + `.flow`)
- Wide box: `<div class="mi wide">`, `max-width:1320px`. The flow inside is scaled up with `zoom:1.7`, so build it at normal size and let zoom make it big.
- Building blocks are in `flow.css` (next to this file); copy it into the deck's `<style>`. Layout is left to right:
  - `.flow`: the container row
  - `.fnode`: a box (logo or emoji + label, `<small>` for a sub-label). Variants: `.hl` (highlighted), `.dash` (optional or external), `.row` (horizontal), `.gwn` (wider gateway node)
  - `.farr`: an arrow `⟶` with an optional `<small>` label
  - `.fcol` / `.fgrid`: stacked or 2-column groups of nodes; `.wide` spans both columns
  - `.pods`, `.gpun`, `.gpus`, `.fabric`: GPU/cluster nodes
- Example:
```html
<div class="mi wide">
  <button class="mx" onclick="closeModal('m-gw')">×</button>
  <h2>Gateway: <i class="lg lg-litellm wm"></i> in front of everything</h2>
  <div class="flow">
    <div class="fnode"><span class="em">🤖</span>Apps &amp; agents<small>OpenAI-compatible client</small></div>
    <div class="farr">⟶<small>virtual<br>key</small></div>
    <div class="fnode hl gwn"><i class="lg lg-litellm wmb"></i><small>keys · budgets · routing</small></div>
    <div class="farr">⟶<small>provider<br>key</small></div>
    <div class="fgrid">
      <div class="fnode row"><i class="lg lg-openai"></i>OpenAI</div>
      <div class="fnode row"><i class="lg lg-claude"></i>Anthropic</div>
      <div class="fnode row dash wide"><i class="lg lg-ollama"></i>self-hosted</div>
    </div>
  </div>
</div>
```

### Logos
- Use real logos, inlined as data URIs in one CSS class each: `.lg-name{background-image:url(data:image/svg+xml;base64,…)}`. Use them as `<i class="lg lg-name"></i>`. Sizes: `.lg` 1.1rem square, `.lg2` larger, `.wm` / `.wmb` for wordmarks.
- Source: GitHub raw, e.g. `https://raw.githubusercontent.com/lobehub/lobe-icons/master/...` or the project's own repo. The devcontainer firewall blocks jsdelivr; GitHub raw works.
- Monochrome light-grey logos (`fill="#e5e7eb"`) vanish on the light theme. Add `html[data-theme=light] .lg-name{filter:invert(.85)}` for each.

## Sizing summary
| Content | max-width |
|---|---|
| Card modal (default) | 700–720px |
| Side-by-side comparison | 820px |
| Simple 3-step sequence, little text | 620px |
| Diagram modal | 1320px (`.mi.wide`, flow `zoom:1.7`) |
