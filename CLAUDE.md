# Presentation Guidelines

Single-file HTML slide decks for a live audience. Detailed recipes live in project skills (`.claude/skills/`); use the matching one before working on that area:

| Skill | Use when |
|---|---|
| `deck-scaffold` | Creating a new deck (copy its `template.html`), or changing navigation, keyboard, touch, progress, counter or theme |
| `deck-modals` | Adding or changing a modal or an "explain →" button |
| `deck-patterns` | Choosing or changing per-section background patterns |
| `print-export` | Print / PDF setup, or debugging how a deck prints |

## Core rules

- **Base font `html { font-size: 26px }`.** At the browser default (16px) the presenter has to zoom to ~150% before the audience can read comfortably; at 26px all rem-based sizing is presentation-ready at 100% zoom. Size everything else in `rem`/`em`.
- **One `goTo(n)`** handles all navigation and the boundary checks; **one `updateUI()`**, called after every navigation, syncs all indicators. State is only `cur` and `total`.
- **All colours via theme variables**; every deck supports dark and light themes.
- **Every deck must print:** "Save as PDF" in Chrome and Firefox gives one slide per 16:9 landscape page, with all interactive UI hidden.
- **Modals are optional depth.** Someone who skips them must not miss anything needed for later slides. One modal per concept.
- Speaker notes and talking points go in the deck's companion `.md` file, not on slides.

## Slide layouts

Each slide: an optional `.part` label (section, small caps), an `h1` (accent span `.a` on the key phrase), then a `.body` that fills the remaining height. One idea per slide. The CSS for the base layouts is in the scaffold template.

| Layout | Classes | Use for |
|---|---|---|
| Hook quote | `.hook` > `blockquote` + `.sub`, `.hook-byline` | Opening slide: a provocative quote and one framing sentence. No `.part`, no `h1`, no pattern. |
| Big statement | `.big` > `.m` (`strong` = accent) + `.s` | A single claim or turning point the audience should remember. Use sparingly; it marks shifts in the argument. |
| Bullets | `ul.b` (`li.w` = warning colour, `.sm` = denser) | 3–5 points, each one line or two. Bold the key term. |
| 2×2 quadrant | `.quad` with `.qhdr`, `.qrlbl`, `.qcell.q-sl/.q-sf/.q-is/.q-if` | Trade-offs along two axes. Each cell: label, one-sentence description, examples in `.qe`. Highlight the target quadrant. |
| Table | `.tbl` | Structured comparisons; first column is the accent key, last column muted. |
| Two columns | `.tc` with `.col-h` headers | Before/after, contrast, or text beside an example. |
| Steps | `.steps` > `.step` (`.sn` number, `.sn.opt` = optional) | Demo scripts and procedures. |
| Takeaways | `.tks` > `.tk` (`.tkn` big faint number + `.tkt`) | The closing summary, 3–4 items. |
| Callout | `.callout.g` (positive) / `.callout.r` (warning) | The one sentence to remember on a dense slide. |
| Footnote | `.fn` | Sources and caveats, pinned to the bottom of the slide. |

When a deck needs a new layout, add it to that deck's CSS with theme variables, and to this table once it proves reusable.
