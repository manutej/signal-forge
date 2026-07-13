# PPTX mapping — the translation contract for Office-culture buyers

When `FORMAT ∈ {pptx, both}`, the deck ships as `.pptx` built with the `pptx` skill. The narrative spine, the numbers, the sign-here bijection, and the source-tag discipline are **identical** to the HTML deck — only the surface changes. This file is the translation contract: same argument, Office body.

Build the `.pptx` from the SAME `SYNTHESIS.md` and the SAME `design/tokens.css` values — never re-key numbers, never re-pick colors. The `.pptx` is a projection of the same synthesis (one-directional flow holds across formats).

---

## When to choose pptx

Choose `pptx` (or `both`) when:
- **Procurement requires an attachment** — the buyer's process ingests a file into a portal/records system; a URL won't clear it.
- **Projector-only / locked-down room** — no modern browser on the presenting machine, or IT blocks local HTML/JS.
- **Exec pre-reads** — the sponsor forwards a deck that must open in Outlook/PowerPoint on any device, edit-able by their team.
- **The buyer's culture is Office-native** — they live in PowerPoint; an HTML artifact reads as foreign.

Otherwise default to HTML (`deck-spec.md`) — it is faster, interactive, and self-contained. When in doubt in an Office-heavy account, ship `both`: `.pptx` as the leave-behind of record, HTML link/QR as the "see it live" appendix.

## Archetype → pptx layout mapping

| Archetype | PPTX layout | Notes |
|---|---|---|
| `cold-open` | Title-on-visual: one large image/shape + a short title, no bullets | Big observation as the title; source tag as a small caption |
| `tells` | 2–3 content cards (icon-in-circle + header + one line) across the slide | One tell per card; source tag in the card foot; NOT a bullet list |
| `cost-of-inaction` | Big-stat callout (60–72pt figure) left, derivation rows right | EST badge next to the figure; each derivation row source-tagged |
| `offer-bijection` | **Native 3-column table**: TELL / SCOPE / PRICE, one row per tell | The load-bearing slide — keep it a real table; phase-2 row visually distinct by label+shape |
| `proof` | Two-column: demo panel (QR image + CTA) left, proof points right | QR as a high-res PNG; proof numbers source-tagged |
| `gates-timeline` | Horizontal process/timeline graphic (numbered markers) | Real gate durations; keyed to gates not dates |
| `pricing-shapes` | 3 comparison columns, recommended column lifted | Billable unit line in each; floor never shown |
| `the-ask` | Near-empty closing slide, one line + signature image | One step, one date, one sentence |

Use varied layouts (per the pptx skill: don't repeat one layout, don't center body text, no accent stripes/underlines under titles — those read as AI filler).

## Token → theme mapping

Translate `--sf-*` values into a PowerPoint theme (`theme1.xml` / pptxgenjs defineLayout), once, then use theme references throughout:

| `--sf-*` token | PPTX theme slot |
|---|---|
| `--sf-text-primary` | `dk1` (primary text) |
| `--sf-surface-0` | `lt1` (background) |
| `--sf-text-secondary` | `dk2` |
| `--sf-surface-1` | `lt2` |
| `--sf-lead` | `accent1` |
| `--sf-support` | `accent2` |
| `--sf-success` / `--sf-warning` | `accent3` / `accent4` |
| `--sf-border` | table/border color |
| `--sf-font-display` | `majorFont` (headings) |
| `--sf-font-text` | `minorFont` (body) |

- **Font safety:** PowerPoint renders fonts on the buyer's machine. If `--sf-font-*` names a webfont Office lacks, substitute a metric-compatible safe font (Calibri/Arial body; Cambria/Century Schoolbook display) and note the substitution — do not ship a font that won't resolve on the buyer's install (see pptx skill Typography). Keep the accent color exact; approximate the typeface if you must.
- **Contrast:** re-verify WCAG AA on the substituted palette (projector gamma washes low-contrast pairs). No failing pair ships.

## Motion → build steps (not animation soup)

HTML choreography does not translate to PowerPoint animation. Convert **meaning-bearing** motion into discrete **build steps** (appear-on-click); drop **atmospheric** motion entirely.

| HTML pattern | PPTX equivalent |
|---|---|
| `row-reveal` (bijection) | Appear build: each row appears on click, tell→scope→price order preserved |
| `stagger-columns` (pricing) | Appear build: three columns appear in sequence on click |
| `number-ticker` | No count-up — show the final figure; optional single "Grow/Emphasis" once, sparingly |
| `timeline-draw` | Wipe-from-left on the timeline graphic, one build |
| `claim-rise` | None — title is simply present (word-by-word entrance reads as gimmick in Office) |
| `draw-on`, `spotlight-follow`, `marginalia-drop`, `glow-fill`, `signature-reveal` | Dropped — replace with a static, well-composed visual |

Rule: **≤1 build interaction per slide**, only where it aids comprehension (the bijection, the pricing reveal). Never entrance-animate every element — that is the "animation soup" that reads as amateur. A calm static slide beats a busy animated one.

## What is lost, and the compensations

| Lost in pptx | Compensation |
|---|---|
| Live/touchable demo, cursor spotlight, self-drawing illustration | **QR + short link to the HTML deck / demo-forge artifact** on the `proof` slide (and a closing appendix slide) — "open this to see it live" |
| Deep-linkable slide anchors | Slide numbers + a one-line contents slide for reference in email threads |
| prefers-reduced-motion elegance | Static-by-default is already reduced-motion-safe; keep contrast high |
| Deterministic single-file offline render | `.pptx` is already a single offline file — parity here; embed fonts on export (`Save > embed fonts`) so it renders on any machine |
| Interactive overview grid | A contents/agenda slide near the front |

## Parity checks (before shipping the pptx)

- ▢ Same 8 beats, same order, same claims as the HTML deck.
- ▢ Every number identical to SYNTHESIS; every figure source-tagged; every estimate `EST`-flagged.
- ▢ The `offer-bijection` slide is a real 3-column table with no orphan tell/scope; phase-2 rows distinct by label+shape.
- ▢ Three pricing shapes with billable units; floor not shown, not breached.
- ▢ WCAG AA on the (possibly substituted) theme palette; fonts embedded on export.
- ▢ QR/link back to the live HTML deck present.
- ▢ pptx skill visual QA (subagent, fresh eyes) run: no overflow, no overlap, no leftover placeholder text.
- ▢ Built from SYNTHESIS + tokens.css directly — not re-keyed from the HTML file. On any SYNTHESIS change, regenerate both formats — never hand-patch one.
