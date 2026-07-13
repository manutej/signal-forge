# Deck spec — the exact single-file HTML deck artifact

This is the buildable contract for `DECK_HTML`. Every requirement is a **checkable predicate** (marked `▢`). A deck is not DONE until every predicate holds. This spec is the acceptance spine referenced by SKILL.md H6.

The deck is one HTML file. It is not a website, not a slideshow app, not a build project. It opens by double-click, works on a plane, and forwards to a phone. Build it once to this spec; render any prospect by swapping the `--sf-*` token block.

---

## 1. Document structure

- ▢ **One file.** `05-deck/deck.html`. All CSS in one `<style>`, all JS in one `<script type="module">`, all illustrations as inline `<svg>`. No sibling `.css`/`.js`/image files.
- ▢ **Zero network dependencies at present time.** The deck renders fully with the network cable pulled. Two legal font/library strategies:
  - **Embedded (preferred for leave-behind):** anime.js v4 ESM source pasted inline; fonts subset and base64-embedded via `@font-face { src: url(data:font/woff2;base64,…) }`.
  - **CDN-with-offline-fallback (permitted):** load anime.js v4 from `https://cdn.jsdelivr.net/npm/animejs@4.0.2/+esm` inside a `try/catch`; on failure (`offline`), the deck must still render every slide with all choreography collapsed to the reduced-motion path. Fonts always self-hosted/embedded — never a bare Google Fonts `<link>` as the only source.
  - ▢ Predicate: disconnect network, hard-reload — all 8 beats readable, no missing glyphs, no unstyled flash.
- ▢ **No inline event handlers** (`onclick=` etc.) and no `eval`. All wiring in the module script. (Keeps CSP-clean for prospects who open it inside a locked-down browser.)
- ▢ **Valid, balanced markup.** Run the tag-balance check (§9). One `<h1>` (deck title, on cold-open); one `<h2>` per slide (the claim).
- ▢ **Deterministic.** No `Math.random()` in layout or motion timing — a re-open looks identical. Seeded jitter for hand-drawn wobble is fine if the seed is fixed.

## 2. Slide geometry

- ▢ **16:9 stage.** Each slide composes on a 1280×720 logical stage, scaled to fit the viewport with a **letterbox** (bars in `--sf-anchor`), never stretched — preserve aspect ratio.
- ▢ **Responsive letterbox.** On viewports wider/taller than 16:9, center the stage and letterbox the remainder. Content never crops.
- ▢ **Mobile 380px portrait fallback.** At `max-width: 880px` the deck switches from a horizontal 16:9 filmstrip to a **vertical portrait stack**: each slide becomes a full-height card, type reflows to a single column, multi-column archetype grids collapse to one column (order top-to-bottom = reading order), constructed-type titles fall back to a webfont `<h2>`. Readable and tappable at 380px wide with no horizontal scroll.
- ▢ **Safe margins.** Content stays inside a 6% inset on the stage; nothing touches the letterbox edge.

## 3. Navigation contract

- ▢ **Keyboard:** `→` / `Space` / `PageDown` → next; `←` / `PageUp` → previous; `Home`/`End` → first/last; `Esc` → overview grid; `n` → toggle presenter notes.
- ▢ **Swipe:** on touch, horizontal swipe ≥60px in ≤600ms advances/retreats one slide. No accidental double-axis scroll.
- ▢ **Progress rail:** a fixed 2–4px top rail whose fill = `(currentIndex+1)/total`, in `--sf-lead`. Thumb-discoverable (4px) on mobile.
- ▢ **Counter + overview:** a counter pill (`01 / 08`) opens an overview grid (thumbnails of every slide, click to jump) — random access for the "can you go back to the pricing slide?" moment.
- ▢ **Deep-linkable anchors:** each slide has `id="slide-<beat-name>"` (e.g. `#slide-offer-bijection`); loading the URL with a hash lands on that slide. The hash updates on navigation so a presenter can copy a link to one slide.
- ▢ **Presenter notes toggle:** each slide may carry a `<aside class="notes" hidden>`; the `n` key (and a corner button) toggles them. Notes are speaker-only cues (NOT the leave-behind captions) — hidden by default, never printed.
- ▢ **Focus + reachability:** every interactive control (counter, overview thumbs, notes toggle) is keyboard-reachable and `Tab`-ordered; visible focus ring in `--sf-lead`.

## 4. Tokens consumption (`--sf-*` only)

The deck reads **only** CSS custom properties from `design/tokens.css` for anything themed. Hard-coded hex or px for a themed value is a defect. The deck consumes exactly this `--sf-*` surface (design-dna emits it; if a name is absent, the deck falls back to a documented default and logs it):

**Color**
```
--sf-surface-0            --sf-surface-1   --sf-anchor
--sf-text-primary           --sf-text-secondary     --sf-text-muted
--sf-lead        --sf-support      --sf-border
--sf-glow          --sf-success            --sf-warning
```
**Type**
```
--sf-font-display   --sf-font-text   --sf-font-mono   --sf-font-margin
--sf-text-xs … --sf-text-3xl   (modular type scale, rem)
--sf-weight-body   --sf-weight-strong   --sf-weight-display
```
**Space / shape**
```
--sf-space-1 … --sf-space-8   (8px base)   --sf-radius-md   --sf-shadow-md   --sf-stage-inset
```
**Motion** (consumed by the choreography; see `motion-grammar.md`)
```
--sf-ease-standard  --sf-ease-out  --sf-ease-in-out
--sf-dur-instant --sf-dur-quick --sf-dur-base --sf-dur-arrive --sf-dur-draw --sf-dur-cinema
--sf-stagger-fast --sf-stagger-base --sf-stagger-slow
```
- ▢ Predicate: `grep` the file for `#[0-9a-fA-F]{3,6}` and `\d+px` inside themed rules — every hit is either inside `tokens.css`-mirrored fallbacks or a non-themed structural value (e.g. `1px` hairline, `50%` radius). No themed color/size hard-coded.
- ▢ Predicate: swapping the `:root` `--sf-*` block for a second prospect's `tokens.css` re-themes the whole deck with zero other edits.

## 5. Performance budget

- ▢ **Total ≤2.5MB** on disk (embedded fonts included). Prefer ≤500KB; 2.5MB is the hard ceiling for heavy embedded-font cases.
- ▢ **First paint <1s** opening the local file (cold, no cache).
- ▢ **60fps animations** — only `transform` and `opacity` are animated (no layout-thrashing `width`/`top` tweens on the hot path). `will-change` used sparingly on the active slide only.
- ▢ **≤2 simultaneous active animations** — `IntersectionObserver` plays a slide's choreography once on entry and does not run off-screen slides.
- ▢ **Zero console errors** and zero uncaught promise rejections across a full keyboard walk of every slide, desktop + mobile emulation.

## 6. Accessibility floor

- ▢ **WCAG 2.2 AA contrast** on every foreground/background pair, verified against the token matrix (body text ≥4.5:1, large/display ≥3:1). No failing pair ships. Captions and source tags included.
- ▢ **prefers-reduced-motion honored:** one global gate; every draw-on, rise, ticker, and spotlight collapses to a ≤200ms fade or final-state snap (full table in `motion-grammar.md`). No information is conveyed by motion alone.
- ▢ **Semantic structure:** slides are `<section>`; claim is a real `<h2>`; charts have a text alternative (a caption stating the takeaway + the numbers). Decorative SVG is `aria-hidden`.
- ▢ **Not color-alone:** any status/encoding (e.g. deferred phase-2 row, EST flag) is distinguished by label/shape, not hue only.
- ▢ **Keyboard-complete:** the entire argument is navigable and readable with keyboard only.

## 7. Leave-behind mode

When `MEETING_CONTEXT = leave-behind` (and always as a graceful default):
- ▢ **Self-narrating captions on:** every slide carries a visible caption block that states the claim in a full sentence, so the argument survives with no speaker. (In-room/remote may set these terse or off; leave-behind forces them on.)
- ▢ **Autoplay off, always.** The deck never advances itself; the reader drives. Choreography plays once per slide on entry, then rests.
- ▢ **The argument is complete on paper:** the bijection, the numbers with sources, the gates, the ask — all readable without narration. Predicate: hand the file to someone who missed the meeting; they can restate tells → cost → offer → ask unaided.

## 8. Print stylesheet

- ▢ `@media print`: letterbox/animation chrome removed; each slide becomes one page (`break-after: page`), motion frozen to final state, spotlight/progress/counter hidden, presenter notes hidden, captions and source tags kept, background switched to paper-safe (`--sf-surface-0` light or white) with ink-safe text. WCAG AA preserved on paper.
- ▢ Predicate: browser Print-to-PDF yields one clean page per slide, no clipped content, every number + source legible in grayscale.

## 9. Ship checks (run before declaring DONE)

Tag balance + size + structure (adapt the motion-stack validator):
```python
import re
s = open('05-deck/deck.html').read()
for o,c in {'<svg':'</svg>','<section':'</section>','<style':'</style>',
            '<script':'</script>','<defs':'</defs>','<aside':'</aside>'}.items():
    oc=len(re.findall(re.escape(o)+r'[\s>]',s)); cc=s.count(c)
    print(('OK' if oc==cc else 'MISMATCH'), o, oc, cc)
print('KB', round(len(s.encode())/1024,1))          # ≤ 2560
print('h1', len(re.findall(r'<h1[\s>]',s)))          # == 1
print('h2', len(re.findall(r'<h2[\s>]',s)))          # == slide count
print('inline handlers', len(re.findall(r'on\w+=',s)))  # == 0
```
Manual: open at 1440×900 and 380×820; disconnect network + reload; toggle reduced-motion; keyboard-walk every slide watching the console; deep-link one hash; Print-to-PDF. Then run the design-rigor QA ladder and confirm the Stage-3b block. **A predicate that fails is fixed by regeneration, never by hand-patching the shipped file.**
