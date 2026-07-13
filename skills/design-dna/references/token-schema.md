# Token schema — the design-dna ⇄ artifact contract

`design/tokens.css` is the **only** interface between design-dna and every artifact
skill (pitch-deck, demo-forge, dashboard, docs, workshop-kit, account-copy). Artifact
skills reference these variable **names** and nothing else. They never read a hex, never
define their own colors, never invent a variable. This file is the versioned contract
that makes "decks, dashboards, demos, and docs are visibly the same family" a
checkable fact rather than a hope.

**Schema version: `sf-tokens/1.0`.**

## 0. The compatibility rule (read first)

- Artifact skills bind to the **names below**, treated as a stable API.
- **Adding** a token (new ramp step, new semantic role) is backward-compatible → minor bump (`1.0 → 1.1`).
- **Renaming or removing** a token, or **changing a token's semantic meaning**, is a
  breaking change → **major bump** (`1.0 → 2.0`) + a migration note in `design/palette.md`
  and an atom (`type: template`) in `FACTORY/atoms.md`.
- Per-client `tokens.css` values change every run; the **name set and semantics do not**.
  A client re-extraction (rebrand) re-fills values, never renames.
- The harmonizer audits every artifact skill against §1–§7 of this file. Any `var(--sf-…)`
  an artifact uses that is not defined here is a contract violation and blocks ship.

## 1. Required header (exact format)

Every emitted `tokens.css` opens with this comment block, filled per run:

```css
/* ============================================================
   Signal-Forge design tokens
   schema:   sf-tokens/1.0
   client:   <prospect-slug | "house-fallback">
   source:   <prospect-domain | "CETI house default">
   palette:  <named curated palette used | "extracted+harmonized">
   provenance: design/palette.md   (every hex sourced + dated)
   generated: <yyyy-mm-dd>
   dark:     [data-theme="dark"] block present (OKLCH-paired)
   ============================================================ */
:root { /* … light tokens … */ }
[data-theme="dark"] { /* … dark twin, same names rebound … */ }
```

`schema:` and `provenance:` lines are mandatory. A `tokens.css` missing the header, or
whose `palette.md` provenance is incomplete, is **not shippable** (see H8/H9 in SKILL.md).

## 2. Color — system tokens

### Lead ramp (the prospect's identity hue)
`--sf-lead` is the brand's primary hue — it leads heroes, accents, charts, CTAs. It **must**
equal `--sf-lead-500`. The ramp is ten perceptually-spaced steps, 50 lightest → 900 darkest,
generated in OKLCH (hold hue, step lightness; taper chroma at the ends — see
`harmonization-tree.md §Ramp`).

```css
--sf-lead-50   /* tint  — faint wash, hover grounds */
--sf-lead-100  /* tint  — subtle fills, badge grounds */
--sf-lead-200  /* tint  — chart low band, disabled */
--sf-lead-300  /* tint  — borders on lead surfaces */
--sf-lead-400  /* mid   — large text / icon on dark; on-dark lead */
--sf-lead-500  /* BASE  — == --sf-lead; primary brand hue */
--sf-lead-600  /* shade — hover/active on lead CTAs */
--sf-lead-700  /* shade — text-weight lead on light */
--sf-lead-800  /* shade — deep lead, chart high band */
--sf-lead-900  /* shade — near-anchor lead */
--sf-lead      /* alias of --sf-lead-500 (required) */
```

### Support, anchor, surfaces, text
```css
--sf-support          /* secondary brand hue; charts, secondary CTAs, section marks */
--sf-anchor           /* deep near-black; chrome, rules, text-on-light default.
                         House default #262721 [cetiai.co theme-color · 2026-07-08] */
--sf-surface-0        /* page ground — never pure #FFF; carries temperature */
--sf-surface-1        /* raised card / panel */
--sf-surface-2        /* inset / nested panel, table stripe */
--sf-text-primary     /* body + headings on surfaces; ≥7:1 on surface-0 (AAA target) */
--sf-text-secondary   /* supporting copy, captions; ≥4.5:1 on surface-0 */
--sf-text-muted       /* metadata, footnotes; ≥4.5:1 large / ≥3:1 min on surface-0 */
```

### Semantic roles (status, not brand)
Fixed meanings across all clients; hue-tuned toward the brand only within recognizability.
```css
--sf-success   /* positive delta, pass, on-track  — green family */
--sf-warning   /* caution, EST flags, at-risk     — amber family */
--sf-danger    /* failure, negative delta, refuse  — red family */
```
Each must clear 4.5:1 as text on `--sf-surface-0` **and** carry white at ≥4.5:1 when used
as a fill (badge/pill). Verified in the WCAG matrix.

## 3. Typography

```css
--sf-font-display   /* headings/hero; one display face max */
--sf-font-text      /* body/UI; one text face max */
```
Modular scale — **ratio 1.25 (major third)**, base 1rem/16px, rounded to whole px:
```css
--sf-text-xs    /* 0.64rem  ~10px  — legal, table micro */
--sf-text-sm    /* 0.8rem   ~13px  — captions, labels */
--sf-text-base  /* 1rem      16px  — body (anchor of the scale) */
--sf-text-lg    /* 1.25rem  ~20px  — lead paragraph, card title */
--sf-text-xl    /* 1.5625rem ~25px — section heading */
--sf-text-2xl   /* 1.953rem ~31px  — page heading */
--sf-text-3xl   /* 2.441rem ~39px  — hero */
```
Discipline (inherited from `../../forge/references/design-rigor.md`): sentence case, no
decorative fonts, one display + one text face. `--sf-font-display` may equal `--sf-font-text`
when the brand uses a single family.

## 4. Spacing — 8px base

Twelve steps on an 8px rhythm (step 1 = 4px half-step for hairline gaps; steps grow on 8s
then widen for layout). Consumers align **all** padding/margin/gap to these; no raw px.
```css
--sf-space-1   /* 4px   */   --sf-space-7   /* 48px */
--sf-space-2   /* 8px   */   --sf-space-8   /* 64px */
--sf-space-3   /* 12px  */   --sf-space-9   /* 80px */
--sf-space-4   /* 16px  */   --sf-space-10  /* 96px */
--sf-space-5   /* 24px  */   --sf-space-11  /* 128px */
--sf-space-6   /* 32px  */   --sf-space-12  /* 160px */
```

## 5. Radius & shadow
```css
--sf-radius-sm    /* 4px  — inputs, chips */
--sf-radius-md    /* 8px  — cards, buttons */
--sf-radius-lg    /* 16px — panels, modals */
--sf-radius-full  /* 9999px — pills, avatars */

--sf-shadow-sm   /* 0 1px 2px  — resting cards; warm-tinted, not pure black */
--sf-shadow-md   /* 0 4px 12px — raised, hover */
--sf-shadow-lg   /* 0 12px 32px — modal, popover */
```
Shadows tint toward `--sf-anchor` (rgba of the anchor), never `rgba(0,0,0,…)` — pure-black
shadow on a warm ground reads as generic AI slop.

## 6. Motion
```css
--sf-ease-standard  /* cubic-bezier(0.22, 1, 0.36, 1) — default; slow settle, no bounce */
--sf-dur-fast       /* 180ms — hover, focus, small UI */
--sf-dur-base       /* 280ms — most transitions */
--sf-dur-slow       /* 480ms — section reveals, modal entry */
```
Optional (additive, `1.1`): `--sf-ease-exit cubic-bezier(0.55,0,0.55,0.2)`. No bounce/elastic
eases (signals "playful demo"). All motion honors `prefers-reduced-motion`: disable transforms,
keep opacity. (Grounded in owala `motion-curves`.)

## 7. Dark-mode pairing (OKLCH inversion)

The dark twin lives in `[data-theme="dark"]` and **rebinds the same names** — artifacts
never reference a `-dark` variable. Method (per owala `dark-mode-pairing`):

- Convert each light value to OKLCH. **Invert lightness** (`L' ≈ 1 − L` for grounds/text;
  less aggressive for accents), **reduce chroma ~15%** (`C' = C·0.85`), **hold hue** (`H' = H`).
- `--sf-surface-0` inverts most aggressively (warm cream → warm near-black, both with
  temperature; house dark ground `#1A1B16`). `--sf-surface-1/2` step lighter than ground.
- `--sf-text-primary/secondary/muted` invert toward light warm neutrals.
- **Brand accents hold hue.** In dark, the on-ground lead is typically `--sf-lead-400`
  (lifted lightness) so it stays recognizably the brand while clearing contrast.
- `--sf-anchor` in dark is used for the deepest chrome only; text switches to the light
  text tokens.
- **Every pair re-audited in dark** — a pair passing AA in light can fail in dark. The
  dark matrix ships in `palette.md` alongside the light matrix.

## 8. Canonical variable list (harmonizer checklist)

Colors: `--sf-lead-50 … --sf-lead-900`, `--sf-lead`, `--sf-support`, `--sf-anchor`,
`--sf-surface-0/1/2`, `--sf-text-primary/secondary/muted`, `--sf-success`, `--sf-warning`,
`--sf-danger`.
Type: `--sf-font-display`, `--sf-font-text`, `--sf-text-xs/sm/base/lg/xl/2xl/3xl`.
Space: `--sf-space-1 … --sf-space-12`.
Radius: `--sf-radius-sm/md/lg/full`. Shadow: `--sf-shadow-sm/md/lg`.
Motion: `--sf-ease-standard`, `--sf-dur-fast/base/slow`.

Any artifact `var(--sf-…)` outside this set → contract violation. Any name here missing
from a shipped `tokens.css` → incomplete emit, blocks DONE.

## 9. sf-tokens/1.1 — additive extensions (optional; emitted only when an artifact needs them)

These names are **backward-compatible additions** (per §0: adding tokens is a minor bump).
They are **not** part of the required 1.0 emit set in §8 — a `tokens.css` omits them
unless a consuming artifact uses them. The harmonizer treats a `var(--sf-…)` from this
list as **defined** (not a contract violation); an artifact that references one and finds
it absent falls back to the documented default and logs the fallback. These were named by
the pitch-deck (`deck-spec.md`, `motion-grammar.md`, `slide-archetypes.md`) and
demo motion layers.

### Color (additive)
```css
--sf-border   /* neutral divider / hairline rule; distinct from --sf-lead-300 (borders on
                 lead surfaces). Subtle line on surfaces; ~ anchor at low alpha. */
--sf-glow     /* soft radial glow / spotlight tint, derived from --sf-lead; used with
                 mix-blend-mode for cursor-spotlight atmosphere. Decorative only. */
```

### Type (additive)
```css
--sf-font-mono     /* optional monospace face — data/evidence labels, tabular figures, code.
                      The one numeric-label exception to the display+text-face discipline. */
--sf-font-margin   /* optional accent/handwritten face — marginalia asides ONLY; the single
                      sanctioned decorative exception to design-rigor's "no decorative fonts",
                      scoped to ≤4 marginalia moments per artifact. */
--sf-weight-body      /* body font-weight (e.g. 400) */
--sf-weight-strong    /* emphasis weight (e.g. 600) */
--sf-weight-display   /* display/hero weight (e.g. 700) */
```

### Layout (additive)
```css
--sf-stage-inset   /* safe-margin content inset (%) for full-bleed stage artifacts
                      (decks, demo shells); keeps content off the letterbox edge. */
```

### Motion — choreography extensions (additive)
The 1.0 ladder (`--sf-ease-standard`, `--sf-dur-fast/base/slow`, optional `--sf-ease-exit`)
covers UI transitions. Cinematic artifacts (decks, animated demos) need a richer ladder:
```css
--sf-ease-out       /* cubic-bezier(0.16,1,0.30,1) — decelerated, no overshoot */
--sf-ease-in-out    /* cubic-bezier(0.65,0,0.35,1) — symmetric; scrubs/toggles */

--sf-dur-instant    /* ~120ms — hover/press */
--sf-dur-quick      /* ~220ms — small UI transitions */
--sf-dur-arrive     /* ~700ms — word rise, marginalia */
--sf-dur-draw       /* ~900ms — SVG path draw-on, per element */
--sf-dur-cinema     /* ~1100ms — glow fill, big arrivals */

--sf-stagger-fast   /* ~35ms  — per SVG path */
--sf-stagger-base   /* ~80ms  — cards, labels, markers */
--sf-stagger-slow   /* ~200ms — sections, table rows */
```
All choreography still honors `prefers-reduced-motion` (collapse to opacity/final-state) and
holds no bounce/elastic eases (§6).
