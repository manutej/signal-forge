# Motion grammar — the choreography contract

Named motion patterns with exact timing, the token surface they consume, sequencing rules, and the reduced-motion degradation table. Engine: **anime.js v4 ESM + vanilla JS**, no build step (per `deck-spec.md` §1). The patterns are palette- and prospect-agnostic: they reference `--sf-*` motion tokens only, so the same choreography renders for any prospect by swapping `tokens.css`.

Archetypes (`slide-archetypes.md`) call these patterns by name. This file owns the numbers.

---

## The motion token surface (consumed from tokens.css)

The deck maps its internal anime.js values from these `--sf-*` custom properties. If `tokens.css` omits one, the deck falls back to the value shown and logs it.

```css
--sf-ease-standard  cubic-bezier(0.22, 1, 0.36, 1)   /* default: natural arrival */
--sf-ease-out       cubic-bezier(0.16, 1, 0.30, 1)   /* decelerated, no overshoot */
--sf-ease-in-out    cubic-bezier(0.65, 0, 0.35, 1)   /* symmetric: scrubs/toggles */

--sf-dur-instant    120ms   /* hover/press */
--sf-dur-quick      220ms   /* small UI transitions */
--sf-dur-base       400ms   /* most reveals */
--sf-dur-arrive     700ms   /* word rise, marginalia */
--sf-dur-draw       900ms   /* SVG path draw-on, per element */
--sf-dur-cinema    1100ms   /* glow fill, big arrivals */

--sf-stagger-fast    35ms   /* per SVG path */
--sf-stagger-base    80ms   /* cards, labels, markers */
--sf-stagger-slow   200ms   /* full sections, table rows */
```

Default when unsure: `--sf-dur-base` + `--sf-ease-standard`.

## Global gate (declare once, every pattern obeys)

```js
const REDUCED = matchMedia('(prefers-reduced-motion: reduce)').matches;
const HOVER   = matchMedia('(hover: hover) and (pointer: fine)').matches;
const MOBILE  = matchMedia('(max-width: 880px)').matches;
```
Every pattern reads these three. If a pattern below has no reduced-motion fallback, it does not ship.

---

## The named patterns

### `draw-on` — SVG outline draws, then fills
The signature move. Every `<line>/<path>/<rect>/<circle class="line">` inside an illustration draws stroke-by-stroke via anime.js `svg.createDrawable`, then any `class="fill"` element fades in AFTER outlines settle (the "light comes on" beat).
- **Timing:** draw `--sf-dur-draw` (900ms) per element, `delay: stagger(--sf-stagger-fast)` (35ms); fill fades `--sf-dur-cinema` (1100ms) starting ~600ms after the last stroke.
- **Sequence:** `outline stagger (≈900–1100ms total) → fill (1100ms) → rest`. Keep total ≤2.5s.
- **Reduced-motion:** `stroke-dasharray:none; stroke-dashoffset:0; .fill{opacity:1}` — appears fully drawn instantly.

### `number-ticker` — count-up stat
A numeral counts 0→target via `requestAnimationFrame`, eased. **One per deck** (reserve for `cost-of-inaction` OR `cold-open`, not both).
- **Timing:** duration 900–1400ms, ease-out (fast then settle); trigger on IntersectionObserver at 0.5.
- **Reduced-motion:** render final value immediately.

### `claim-rise` — word-by-word
Each word in the `<h2>` claim starts `opacity:0; translateY(14px)`, rises into place with `--sf-stagger-base` (80ms) between words, each word `--sf-dur-arrive` (700ms) `--sf-ease-standard`. Accent words colored `--sf-lead`.
- **Reduced-motion:** all words `opacity:1; transform:none` at once.

### `orbital-cluster` — evidence labels around a figure
Small mono labels positioned around a central figure, each fading in with `--sf-stagger-base`. Pairs with `number-ticker` (big number = claim, labels = evidence orbiting it).
- **Timing:** base delay ~400ms, 80ms interval, `--sf-dur-base` fade each.
- **Reduced-motion:** all labels appear at once. Mobile: drop labels beyond the first 5.

### `marginalia-drop` — the spoken aside
A handwritten-style phrase (`--sf-font-margin`), rotated -2°/-3°, fades in LAST after the slide's main choreography settles (~1500ms). Use on ≤3–4 slides across the deck (e.g. the EST note, the demo CTA). Default marginalia is decoration.
- **Timing:** `--sf-dur-arrive` (700ms) fade, delay ~1500ms.
- **Reduced-motion:** `opacity:1; transition:none`.

### `spotlight-follow` — cursor atmosphere
A soft radial blob (`--sf-glow`) follows the cursor with per-frame easing (factor 0.12), `mix-blend-mode:screen`. **Desktop only** (`HOVER`), **gated to `cold-open` + `the-ask`** — never on data slides (competes with the stat).
- **Reduced-motion / no-hover:** static-centered gentle breathe, or `display:none` on touch.

### `row-reveal` — bijection rows form left-to-right
For `offer-bijection`: each row's three cells (TELL → SCOPE → PRICE) wipe/fade in in order, `--sf-stagger-slow` (200ms) between rows, so the buyer watches each correspondence assemble.
- **Timing:** per cell `--sf-dur-base`, per row offset 200ms; recommended row gets a trailing `highlight-wipe`.
- **Reduced-motion:** whole table visible at once (no information is motion-gated).

### `highlight-wipe` — "this one matters"
A low-opacity accent `<rect>` (≤0.25 opacity, `--sf-lead`) fades over a region, arriving last. Points at the recommended pricing column / bijection row.
- **Timing:** `--sf-dur-arrive`, delay after the section settles.
- **Reduced-motion:** set final opacity via CSS immediately.

### `stagger-columns` — the three shapes / cards rise
For `pricing-shapes` and multi-card `tells`: columns/cards fade+rise in sequence, `--sf-stagger-slow`.
- **Reduced-motion:** all at once.

### `signature-reveal` — the close
On `the-ask`: an SVG signature mark draws on (3 slightly offset underlines for pen-wobble) as the deck's final beat.
- **Timing:** container fade `--sf-dur-cinema`, then underline `draw-on` at `--sf-dur-draw`, `--sf-stagger-slow`.
- **Reduced-motion:** `opacity:1` + strokes final.

### `timeline-draw` — axis then markers
For `gates-timeline`: the axis line draws left-to-right (`--sf-dur-draw`), then gate markers stagger in (`--sf-stagger-base`) — the drawing motion reads as time advancing.
- **Reduced-motion:** axis + markers final instantly.

---

## Sequencing rules (the budget)

- ▢ **One hero motion per slide.** Exactly one pattern carries the beat (`draw-on`, `number-ticker`, `row-reveal`, `signature-reveal`, `timeline-draw`, or `stagger-columns`).
- ▢ **Supporting elements ≤3.** At most three additional patterns (`claim-rise` counts as one). More than that reads as busy, not crafted.
- ▢ **Total slide choreography ≤2.5s to interactive rest.** From slide-enter to the last element settling, ≤2500ms. After rest, the slide is static until the reader acts.
- ▢ **Play once.** IntersectionObserver plays each slide's choreography once on first entry (threshold 0.5); no replay on scroll-back, no off-screen animation.
- ▢ **Reserve the singletons.** `number-ticker` once per deck; `spotlight-follow` on ≤2 slides; constructed-type title once; marginalia on ≤4 slides. Repetition kills the signal.
- ▢ **Data slides stay calm.** On `cost-of-inaction`, `offer-bijection`, `pricing-shapes`, no spotlight and no decorative motion competing with the numbers.

## Reduced-motion degradation table

`prefers-reduced-motion: reduce` (and the CDN-offline fallback path) collapses every pattern:

| Pattern | Degrades to |
|---|---|
| `draw-on` | outline + fill shown final instantly (no stroke animation) |
| `number-ticker` | final value rendered immediately |
| `claim-rise` | all words visible at once, no transform |
| `orbital-cluster` | all labels visible at once |
| `marginalia-drop` | shown, no fade |
| `spotlight-follow` | static-centered gentle breathe, or hidden on touch |
| `row-reveal` | full bijection table visible at once |
| `highlight-wipe` | final tint shown immediately |
| `stagger-columns` | all columns/cards visible at once |
| `signature-reveal` | signature shown final |
| `timeline-draw` | axis + markers shown final |

▢ Predicate: with reduced-motion on, every slide is fully readable and no information is conveyed by motion alone.
