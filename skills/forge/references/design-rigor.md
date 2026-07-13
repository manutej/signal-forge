# Design rigor — the hybrid design-DNA contract

Every client-facing artifact (dashboard, deck, demo, one-pager, workshop material) is built to this contract. The goal: a buyer opens the artifact and feels "a senior designer made this specifically for us" — never "an AI generated this."

## The hybrid rule: whose brand leads

Two layers, always both:

**Layer 1 — CETI chrome (structure + rigor).** The house standard supplies the skeleton:
- Anchor dark: `#262721` [cetiai.co theme-color · 2026-07-08] for text-on-light and chrome-on-dark.
- Typographic discipline: one display face + one text face maximum; a modular type scale; sentence case; no decorative fonts.
- Spatial rhythm: consistent spacing scale (8px base), generous whitespace, editorial column widths.
- Motion discipline: purposeful reveals only, honoring prefers-reduced-motion; no ambient animation soup.
- Voice: confident, concrete, lean — "90-day deliverables, not 200-page reports." Numbers over adjectives.

**Layer 2 — prospect palette (leads the surface).** The design-dna skill extracts the prospect's real brand colors from their public materials and harmonizes them. The prospect's hue leads heroes, accents, charts, and CTAs — the artifact should feel *already theirs*. CETI chrome anchors text, grid, and rigor underneath.

If no prospect palette can be extracted (no site, unusable brand), fall back to CETI house style and log it in UNKNOWNS.md.

## Palette pipeline (executed by the design-dna skill)

1. Fetch the prospect's site + any public brand surfaces; collect every hex/rgb (CSS, SVG logos, og-images described).
2. Harmonize: map onto curated palettes — use the `dict-color` skill (Sanzo Wada dictionary) and/or `owala-design:owala-colors` when installed — to pick a lead, a support, and a dark anchor that keep the prospect's identity while fixing muddy or clashing values.
3. Audit every foreground/background pair to WCAG 2.2 AA minimum — use `owala-design:wcag-contrast` when installed; otherwise compute contrast ratios directly. No failing pair ships.
4. Emit `design/tokens.css` (CSS custom properties for color, type scale, spacing, radius, shadow, and motion) — use `owala-design:design-tokens` when installed — plus `design/palette.md` documenting each color's source URL and date. The tokens conform to the **versioned `sf-tokens` schema**: `../../design-dna/references/token-schema.md` is the authoritative variable set (names + semantics + the dark-mode rebind). Artifact skills bind to those names only; a `var(--sf-…)` not defined there is a contract violation that blocks ship.

Every artifact skill consumes `design/tokens.css`. One palette per prospect, defined once, used everywhere — decks, dashboards, demos, and docs must be visibly the same family.

## Artifact QA ladder (before Stage-3b citation audit)

1. **Render check** — open/execute the artifact; zero console errors; all fonts and assets load offline (single-file artifacts embed everything).
2. **Read-through as the buyer** — does every section answer a question the sponsor actually has? Cut anything that exists to impress rather than inform.
3. **CFO pass** — every number visible? source-tagged? Does the pricing table trace to the floor math?
4. **Sign-here check** — is the tells ↔ scope ↔ price bijection visible or reconstructible from the artifact?
5. **Contrast + mobile pass** — WCAG AA pairs, readable at 380px width, print-clean if a doc.
6. **Slop pass** — remove: generic stock metaphors, centered-everything layouts, gradient soup, filler adjectives ("cutting-edge", "seamless"), em-dash chains, bullet walls. Replace with specifics.

## Skill composition table

Prefer these installed skills per artifact type; degrade gracefully (build by hand to the same standard) when absent:

| Artifact | Prefer | Also |
|---|---|---|
| Client dashboard | `editorial-dashboard` or `milton` | `bertin` for any chart |
| Pitch deck (HTML) | `motion-stack` | `theme-factory`, `frontend-design` |
| Pitch deck (.pptx) | `pptx` skill | brand tokens from design/ |
| Animated explainer / demo film | `ceti-explainer` (+ `motion-media-l2`) | `svg-animation-techniques` |
| Interactive demo / prototype | `generative-ui`, `frontend-design` | `shadcn-concept-page` for React |
| Charts anywhere | `bertin` (encode correctly first) | `owala-design` tokens |
| Docs / contracts / SOWs | `docx` skill | `pdf` for signed-form output |
| Spreadsheet models | `xlsx` skill | floor-math worksheet template |
| Color work | `dict-color`, `owala-design:*` | `wcag-contrast` audit |

## Format defaults

HTML-first: single-file, self-contained, offline-capable artifacts are the default deliverable (fast to ship, interactive, impressive). Produce .pptx/.docx/.xlsx when the buyer's procurement or meeting culture demands Office formats — the deck and doc skills carry both paths. Every HTML artifact is mobile-ready: sponsors forward links to phones.
