# Good Practice — handover

Paul Hammond has approved the look of this illustrated guide to software engineering. **Keep the existing illustrations and design.** The next project is a standalone site where Paul can edit the writing and an agent can help with design and new artwork. No new repository, publishing platform or editor has been chosen yet.

## Start here

Open [index.html](index.html) directly in a browser. Try **Start reading**, then follow the essays in order. Everything except the links to GitHub works offline. There is no build, JavaScript, package install or server.

The five HTML pages, [style.css](style.css) and `assets/` are the whole site. Copy those together, including both font licences. Keep a copy of this document with the project. Take desktop and phone screenshots before changing anything; those are your visual baseline.

## What the writing is for

The original skills explain *why* the advice matters. As the agent instructions get shorter, these essays preserve the reasoning for human readers. Don't turn them back into rules for a model. Start with a decision a reader can picture, show how a plausible choice goes wrong, and give them something to try. Introduce the technical term once the reader has felt the problem. Use plain British English.

The running example is a cinema. Mae holds F7 at 7:00. If she hasn't paid, Jo can take it at exactly 7:10. The old till disagrees until 7:11. That's intentional: the third essay distinguishes observed behaviour from the rule the cinema wants. In the fourth essay, Mae pays at 7:05 instead. A paid booking must survive the deadline.

| Essay | Question | Original skill | Artwork in `assets/` |
| --- | --- | --- | --- |
| [Test-driven development](test-driven-development.html) | What happens in the very first second the hold expires? | [tdd](../../claude/.claude/skills/tdd/SKILL.md) | `essay-0.webp` · traffic light |
| [Hexagonal architecture](hexagonal-architecture.html) | Why do the till and website give different answers? | [hexagonal-architecture](../../claude/.claude/skills/hexagonal-architecture/SKILL.md) | `essay-1.webp` · hub and plugs |
| [Characterisation tests](characterisation-tests.html) | How do we tidy up the till without changing its behaviour? | [characterisation-tests](../../claude/.claude/skills/characterisation-tests/SKILL.md) | `essay-2.webp` · instant camera |
| [Ubiquitous language](ubiquitous-language.html) | What could go wrong if we call a hold a booking? | [ubiquitous-language](../../claude/.claude/skills/ubiquitous-language/SKILL.md) | `essay-3.webp` · speech bubbles |

The local links above assume this dotfiles checkout. For the original, pre-condensation sources after a move, use [the skills at the revision used for this guide](https://github.com/citypaul/.dotfiles/tree/67d1b74409be1023016e2e6bc8731a33ce0ed4a9/claude/.claude/skills). The public links in the essays currently follow `main`; decide whether they should point to that historical snapshot before launch.

## Preserve the visual language

Use the version Paul approved on 28 December 2026 as the visual baseline for the standalone site. The earlier prototype at `9f7c167` has the old masthead and a misaligned pencil.

- Treat the site as a small illustrated book. Keep the cream paper (`#fcf9f1`), near-black ink (`#211f1b`), generous margins, orange accents (`#f35b27`), `book.svg` and walking computer. Let the drawings carry the personality. Set the entire title upright. Leave the masthead free of decorative lines, underlines and labels above the title. Place essay bylines below the introduction.
- Use the bundled Fraunces for headings, DM Sans for body text, and small monospaced labels for numbering. The reading column is `35em`. Keep the colour of each essay's cover and its worked example in sync.
- The hero is [walker.webp](assets/walker.webp), 1200 × 800. The four spot illustrations are 768 × 512. Their peach, mint, yellow and pink panels come from CSS, **not the images**. The images use `mix-blend-mode: multiply` to let the paper show through.

The cream paper and Fraunces are deliberate choices despite Impeccable flagging them as common defaults. On desktop, align the **book icon**, not the words “Good Practice”, with the left edge of the title. If you redraw the computer, check that the eraser and tip follow one straight line behind it.

### Brief for a new illustration

Choose one physical object that makes the lesson easier to remember. Open the [traffic light](assets/essay-0.webp) and [camera](assets/essay-2.webp) and supply them as visual references to image generation. Use the walker as a reference for character work. This is a reusable brief, not a verbatim record of the original prompts:

> Draw a single [object] as a friendly editorial spot illustration for a pocket field guide. Match the reference drawings: slightly wobbly black pen outlines, lighter interior lines, sparse cross-hatching, a few lively motion marks and a restrained wash of [accent colour]. Give it a clear silhouette and a little personality. Centre it on clean white with generous clear space on every side, landscape 3:2. No lettering, numbers, frames, coloured backdrop, gradients or 3D rendering.

Export a new WebP without overwriting the approved art. Judge it beside the existing four at actual card size, then in the larger essay opener. Check the number stays clear, the ink has similar weight, and there is no visible white rectangle or cropped detail. Describe the drawing in the opener's `alt`; the linked card repeats the title, so its image has empty `alt`.

## First task for the standalone site

Ask Paul **where he wants to edit an essay**: in a text file or in a browser. Let that answer drive the tooling. If text files suit him, one Markdown file per essay with title, summary, order, image, alt text, colour and source link is enough. Generate the index and previous/next links from the same data. Keep the HTML output readable without JavaScript. Don't add a CMS or publish anything without agreement.

Until then, edit the essay HTML directly. If a title or summary changes, update the index card and any adjacent navigation too. A new essay also affects the “of 04” labels. Keep the comparison panels as real text, not images.

## Review loop

1. Compare desktop and mobile renders against the approved version. Check long headings, artwork scale, and the transition between four, two and one column. Test at 320, 390, 768, 1050, 1051 and 1440 pixels.
2. Have a fresh reader review the reasoning against the original skill. Check the times and terminology across essays. Address the findings, then review the changed pages again.
3. Follow **Start reading** through all essays and back to the index. Try the grid/list switch with Tab and the arrow keys. Check visible focus, zoom, image loading and link destinations. Run an accessibility scan on desktop and mobile.

The approved revision passed Chrome layout checks at 16 widths from 320 to 1600 pixels, keyboard and navigation checks, and desktop/mobile axe scans on all five pages. Those checks were local, not a committed test suite. Safari, Firefox and the eventual hosting environment still need a pass.
