# Slide archetypes — the library mapped to the 8-beat spine

Eight archetypes, one per narrative beat, plus dense/sparse variants. Each specifies: **layout grid** (regions + proportions on the 1280×720 stage), **typed content slots** (what goes where + max word count), **motion pattern** (named, from `motion-grammar.md`), **chart** (encoding, if any), **acceptance checks**. This library is shared and read-only across prospects (SKILL H4); the prospect changes via SYNTHESIS content + `--sf-*` tokens, never by forking an archetype.

Conventions: word caps are hard ceilings — over the cap, cut or move to the caption/notes, do not shrink type below the scale floor. Every number slot is filled ONLY from SYNTHESIS and carries a visible source tag. Charts follow `bertin`: encode to the data's structure (nominal / ordered / quantitative), one message per chart, prospect palette, source tag under the figure.

---

## Beat 1 — `cold-open`

**Purpose:** one observation about THEIR world; earn attention. No agency intro.

- **Grid:** full-bleed stage. Hero illustration or single live figure occupies center 70%; claim baseline-anchored lower-left third; deck title (`<h1>`) small, upper-left.
- **Slots:**
  - `claim` (`<h2>`, ≤14 words) — the observation, in their language.
  - `deck_title` (`<h1>`, ≤6 words) — prospect name + "a proposal".
  - `hero` — one inline SVG OR one big live number (their metric).
  - `source_tag` (≤10 words) — where the observation comes from.
- **Motion:** hero = **draw-on SVG** (or **NumberTicker** if the hero is a figure). Support = **word-by-word claim rise**, **cursor spotlight** (desktop only, gated to this slide). ≤1 hero + ≤2 support.
- **Chart:** usually none. If a single live figure, it is a NumberTicker, not a chart.
- **Checks:** ▢ claim ≤14 words ▢ names their world, not our services ▢ any figure is SYNTHESIS-sourced + tagged ▢ spotlight gated to this slide only ▢ WARMTH honored (cold→industry-level, hot→named/mid-conversation).

## Beat 2 — `tells`

**Purpose:** 2–3 evidenced weaknesses, each with source + live wedge. Respectful, factual.

- **Grid:** claim band top (full width, ~18% height); below, a **2–3 column row** of tell cards (equal width, `--sf-space-4` gutters). Each card: icon/mini-SVG top, tell headline, one evidence line, source tag foot.
- **Slots (per tell, ×2–3):**
  - `tell_headline` (≤9 words) — the weakness, stated as a finding.
  - `evidence` (≤22 words) — the observed fact behind it.
  - `source_tag` (≤10 words) — `[source · yyyy-mm-dd]`, visible.
  - `wedge` (optional, ≤12 words) — the live demonstration hook.
- **Motion:** hero = **draw-on SVG** on the card icons with `--sf-stagger-base` across cards; support = **claim rise**, **per-clause reveal** of evidence lines. Cards fade in staggered, not simultaneously.
- **Chart:** optional mini-encoding inside a card (e.g. a 1-bar comparison) — must be labeled, source-tagged, one message.
- **Checks:** ▢ 2–3 tells, no more ▢ each has a visible source tag ▢ stated respectfully (no mockery) ▢ WARMTH sets directness ▢ each tell reappears in the `offer-bijection` (no orphan tell).

## Beat 3 — `cost-of-inaction`

**Purpose:** what the tells cost per month, from SYNTHESIS math, EST flags shown.

- **Grid:** left 55% = one dominant figure (the monthly/annual cost) with unit + EST flag; right 45% = the derivation (2–4 line arithmetic, each line SYNTHESIS-sourced). Optional strip chart under the figure.
- **Slots:**
  - `cost_figure` (the number, `--sf-text-3xl`) + `unit` (≤4 words, e.g. "/ month").
  - `est_flag` — visible `EST` badge + basis (≤14 words) when the figure is estimated.
  - `derivation` (2–4 rows, ≤10 words each) — the math, each with a source tag.
  - `caption` (≤18 words) — the takeaway sentence.
- **Motion:** hero = **NumberTicker** count-up on `cost_figure` (one per deck — reserve it here or on cold-open, not both); support = **per-clause reveal** on derivation rows, **marginalia drop** for the EST note. Reduced-motion → final value instantly.
- **Chart:** if trend matters, one ordered/quantitative encoding (line or bars over time), one message, source-tagged.
- **Checks:** ▢ figure exists in SYNTHESIS ▢ EST flag + basis shown when estimated ▢ every derivation row source-tagged ▢ no figure invented to make the math close ▢ honest (no inflation).

## Beat 4 — `offer-bijection` (the load-bearing slide)

**Purpose:** the sign-here table — each tell ↔ scope item ↔ price line. The single strongest close mechanism; never cut it.

- **Grid:** claim band top; a **3-column table** filling the rest: **TELL | SCOPE ITEM | PRICE LINE**, one row per tell, equal-height rows, hairline `--sf-border` dividers. Deferred tells render as a visually distinct **phase-2** row (label + shape, not hue alone).
- **Slots (per row):**
  - `tell_ref` (≤7 words) — echoes the beat-2 tell.
  - `scope_item` (≤12 words) — what resolves it.
  - `price_line` (≤8 words) — the line item (or "phase 2" / "included").
- **Motion:** hero = **row-by-row reveal** left-to-right (tell → scope → price wipes in per row, `--sf-stagger-slow` between rows) so the buyer watches each correspondence form; support = **highlight-bar wipe** on the recommended row. Restrained — this slide persuades by structure, not spectacle.
- **Chart:** none — the table IS the artifact.
- **Checks:** ▢ every beat-2 tell appears as a row ▢ no scope item without a tell (no padding) ▢ no tell without a scope item OR an explicit phase-2 row ▢ price lines trace to `pricing-shapes` ▢ reads as a bijection at a glance ▢ plain language (never the word "bijection").

## Beat 5 — `proof`

**Purpose:** PROOF_CONTEXT results + the touchable demo (link/QR) + transparency.

- **Grid:** left 40% = the touchable-demo panel (QR + one-line "call/click this"); right 60% = 1–3 proof points (result + source) and/or the demo screenshot.
- **Slots:**
  - `demo_cta` (≤10 words) + `qr` (inline SVG QR to the demo-forge artifact).
  - `proof_point` (×1–3, ≤18 words each) — result with source tag; EST flagged if modeled.
  - `caption` (≤16 words).
- **Motion:** hero = **draw-on SVG** of the demo device/screen; support = **marginalia drop** on the CTA, **claim rise**. QR renders crisp (vector, not raster) and scannable at 380px.
- **Chart:** optional before/after (two-bar or slope) — one message, source-tagged.
- **Checks:** ▢ QR is vector + scannable on mobile ▢ every proof number sourced ▢ demo link points to a real demo-forge artifact ▢ no unverifiable vendor stats.

## Beat 6 — `gates-timeline`

**Purpose:** critical-path gates + a timeline keyed to them, never to enthusiasm.

- **Grid:** horizontal timeline spanning the stage (left=today, right=go-live); gate markers on the line; below each marker a short label + the real duration; phase bands above.
- **Slots:**
  - `gate` (×2–5) — `name` (≤5 words) + `duration` (≤6 words, sourced/EST) + `owner` (≤4 words).
  - `phase_band` (×2–4, ≤6 words) — pilot / build / scale.
  - `caption` (≤16 words) — "the timeline follows the gates, not our optimism."
- **Motion:** hero = **draw-on** the timeline axis then **stagger** the gate markers in sequence (`--sf-stagger-base`); support = **per-clause reveal** on labels. The line drawing left-to-right = time moving.
- **Chart:** the timeline is a Gantt-lite; keep it honest (real gate durations from SYNTHESIS).
- **Checks:** ▢ every gate is a real critical-path item (licensing, security review, procurement…) ▢ durations sourced or EST-flagged ▢ timeline keyed to gates ▢ no date promised before a gate it depends on clears.

## Beat 7 — `pricing-shapes`

**Purpose:** three pricing shapes; billable unit on the slide; floor never shown, never breached.

- **Grid:** **3 equal columns** — pilot/hybrid (recommended, visually lifted), performance-max, classic retainer. Each column: shape name, billable-unit line, 2–3 bullets, headline price/basis.
- **Slots (per column ×3):**
  - `shape_name` (≤4 words).
  - `billable_unit` (≤10 words) — the contractually defined unit.
  - `terms` (2–3 bullets, ≤10 words each).
  - `price_basis` (≤10 words) — price or how it's computed; EST flagged if ranged.
  - `recommended_flag` on the pilot/hybrid column (label + shape, not hue alone).
- **Motion:** hero = **stagger** the three columns rising in (`--sf-stagger-slow`); support = **highlight-bar wipe** on the recommended column, **NumberTicker** ONLY if not already spent earlier. Restrained.
- **Chart:** none (comparison columns, not a chart).
- **Checks:** ▢ three shapes present ▢ each has a defined billable unit ▢ the cost floor is neither displayed nor undercut by any shown price ▢ recommended shape marked by label+shape ▢ prices trace to SYNTHESIS pricing logic.

## Beat 8 — `the-ask`

**Purpose:** one next step, one date, one sentence.

- **Grid:** near-empty stage; centered single claim; small signature mark + date lower-right.
- **Slots:**
  - `ask` (`<h2>`, ≤16 words) — the one next step + the one date.
  - `signature` — SVG signature mark (draws on).
  - `contact` (≤10 words) — one channel.
- **Motion:** hero = **signature reveal** (draw-on) as the closing beat; support = **word-by-word claim rise**, **cursor spotlight** (gated to this slide). The deck's last frame.
- **Chart:** none.
- **Checks:** ▢ exactly one next step ▢ exactly one date ▢ one sentence ▢ no new numbers introduced here.

---

## Dense vs. sparse variants

Pick per how much SYNTHESIS data the beat carries. Same grid family, different fill.

- **`tells` — sparse (1 strong tell):** single wide card center-stage, larger evidence block, one draw-on illustration. Dense (3 tells): 3-column row above.
- **`cost-of-inaction` — dense:** figure + derivation + a small trend chart. Sparse: figure + one caption line, no chart, more whitespace.
- **`offer-bijection` — dense (4–6 rows):** compress row height, drop per-row illustration, keep the three columns; motion stagger speeds to `--sf-stagger-base`. Sparse (2–3 rows): taller rows, a mini-icon per tell.
- **`proof` — dense:** 3 proof points + demo panel. Sparse: one hero proof point + large QR.
- **`pricing-shapes`** stays 3 columns regardless (the three-shape rule is fixed); sparse just means fewer bullets per column.

**Variant selection rule:** if a beat has ≤1 SYNTHESIS-backed data point, use the sparse variant (whitespace reads as confidence); if ≥3, use dense but never exceed the word caps — overflow goes to the caption or presenter notes, never to smaller type.
