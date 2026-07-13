# Harmonization tree — from candidate set to an audited token palette

Input: the ranked candidate set + identity core from `extraction-protocol.md`.
Output: values for every color token in `token-schema.md`, plus a WCAG matrix that passes.
Governing constraint: **never shift a hue beyond recognizability.** A buyer must look at
the tokens and say "those are our colors" — corrected, not replaced.

## A. Identity-core quality assessment

Score the extracted core on three axes, then branch:

| Symptom | Test | Move |
|---|---|---|
| **Muddy** | OKLCH chroma < 0.04 on a hue meant to lead | Raise chroma toward nearest Wada/Owala named value at the same hue; cap the raise so `ΔH ≤ 8°`. |
| **Too dark/light to lead** | L < 0.35 or > 0.75 for `--sf-lead-500` | Set 500 to L≈0.45–0.60 at the brand hue; the extracted extreme becomes a ramp step (e.g. a very dark brand becomes `--sf-lead-800`), preserving the exact value in the ramp. |
| **Clashing pair** | Two core hues < 30° apart *or* a dissonant interval (e.g. red+green at equal chroma) | Demote the weaker to `--sf-support`, pull it to the nearest Wada **combination** partner of the lead. |
| **Too many** (>3) | Core has 4+ chromatic hues | Keep highest-weight distinct hue as lead, its best Wada/Owala partner as support; the rest become ramp/semantic tuning only. |
| **Single hue** (mono) | Only one chromatic color | Derive `--sf-support` from a Wada combination or Owala neighbor of the lead; flag as *derived* in provenance. |

**Harmonization engines** (prefer installed skills; degrade to hand-computation):
- `dict-color` (Sanzo Wada 159 colors / 348 combinations + JIS) — `generate --near "#lead"`
  to snap the core onto the nearest historically-considered combination; name the result.
- `owala-design:owala-colors` — when the brief wants the soft/warm register; use its
  5-actor cast as lead/support/accent seeds.
- Absent both: map by hand to the nearest named value in the House-fallback palette (§F).

**Bounds (hard):** hue may move `≤ 8°`; lightness and chroma may move freely *only* to
satisfy the ramp and the WCAG matrix. Crossing `ΔH > 8°` from an extracted core color is a
refusal condition — it is no longer their color.

## B. Lead / support / anchor assignment

```
--sf-lead      ← identity-core `lead-candidate`, corrected per §A, set at L≈0.45–0.60
--sf-support   ← `support-candidate` (or derived Wada/Owala partner of lead)
--sf-anchor    ← brand deep neutral if one exists AND it clears chrome contrast;
                 else CETI house #262721 [cetiai.co theme-color · 2026-07-08]
--sf-surface-0 ← brand light ground if warm+near-white; else house cream #FAF9F5
--sf-surface-1/2 ← surface-0 stepped darker by ~3% / ~7% L (warm, never grey)
--sf-text-*    ← anchor for primary; anchor lightened for secondary/muted
--sf-success/warning/danger ← green/amber/red families, hue-nudged ≤15° toward brand,
                 each independently audited
```

## C. Ramp generation (`--sf-lead-50 … 900`)

Generate in OKLCH from `--sf-lead-500`:
1. Convert 500 to OKLCH `(L, C, H)`.
2. Hold `H` for all steps. Set target lightness per step (perceptually even):
   `50:0.97  100:0.93  200:0.85  300:0.74  400:0.62  500:L(base)  600:0.48  700:0.39  800:0.30  900:0.22`
   (if base L falls between 400/600 targets, keep base at 500 and interpolate neighbors).
3. **Taper chroma at the ends** — tints (50–200) and the darkest shade (900) reduce chroma
   ~20–40% so they don't look neon/oversaturated; mids hold full chroma.
4. Round to hex. Verify monotonic lightness (each step darker than the last). `--sf-lead`
   is aliased to `--sf-lead-500`.

Prefer `owala-design:design-tokens` / `dark-mode-pairing` when installed for OKLCH math.

## D. WCAG 2.2 AA matrix procedure (blocking)

Build the matrix of **every foreground × background pair the artifacts actually use** —
audit only shipped pairs (per `owala-design:wcag-contrast`), not the full cross-product.

**Required pairs** (must all pass to ship):

| Foreground | Background | Threshold |
|---|---|---|
| `--sf-text-primary` | `--sf-surface-0` | 4.5:1 (target 7:1 AAA) |
| `--sf-text-primary` | `--sf-surface-1`, `--sf-surface-2` | 4.5:1 |
| `--sf-text-secondary` | `--sf-surface-0` | 4.5:1 |
| `--sf-text-muted` | `--sf-surface-0` | 4.5:1 normal / 3:1 large |
| `--sf-lead` (700 as text) | `--sf-surface-0` | 4.5:1 |
| white | `--sf-lead-500/600` (CTA fill) | 4.5:1 |
| white | `--sf-support` fill, `--sf-anchor` | 4.5:1 |
| `--sf-lead-500` (large/CTA text) | `--sf-surface-0` | 3:1 |
| white | `--sf-success/warning/danger` fill | 4.5:1 |
| `--sf-success/warning/danger` as text | `--sf-surface-0` | 4.5:1 |
| rule/divider (`--sf-lead-200` / anchor@low) | `--sf-surface-0` | 3:1 (visible) |

Thresholds: **4.5:1 normal text, 3:1 large** (≥18pt, or ≥14pt bold). Report APCA Lc as
supplementary, WCAG as the rule.

**Remediation loop (lightness-only):** for any failing pair, nudge **lightness only** in
OKLCH (hold hue and chroma) until it clears — darken the foreground or lighten the
background, whichever preserves identity better. Never fix contrast by shifting hue.
Re-run until **zero failures**. If a required brand pair cannot clear AA without breaking
recognizability (rare), demote that color from a text role to a fill/surface role and pick
a ramp step that passes — record the decision in `palette.md`.

**Then repeat the entire matrix against the dark twin** (`[data-theme="dark"]`). Both light
and dark matrices ship in `palette.md`. A run with any failing pair in either mode is
**not DONE** and must refuse to ship (SKILL.md H9).

## E. Identity-preservation check (blocking)

Before emit, write a one-line side-by-side statement into `palette.md`:

> Identity check: extracted lead `#____` (source: logo mark, <url>, <date>) → shipped
> `--sf-lead #____`. ΔH = __° (≤8 ✓), chroma __→__, L __→__. A buyer sees the same hue,
> corrected for consistency and contrast.

If ΔH > 8° or the statement cannot honestly claim "same color, better", the harmonization
failed — return to §A. This is the human-legible proof that Layer-2 (their brand) survived.

## F. House-fallback palette (the named default)

Emitted only when extraction fails the full ladder (`extraction-protocol.md §5`), or as the
neutral substrate when a brand supplies no neutrals. Every value is a **house constant**,
cited as `CETI house default · design-dna · 2026-07-08` in provenance. Grounded on the CETI
anchor; lead/support drawn from a Wada-considered teal/ochre pairing.

```css
/* CETI house default — schema sf-tokens/1.0, palette "CETI House" */
--sf-anchor:        #262721; /* cetiai.co theme-color · 2026-07-08 */
--sf-lead-50:  #EAF2F0;  --sf-lead-100: #D2E4E0;  --sf-lead-200: #A7CCC5;
--sf-lead-300: #79B1A8;  --sf-lead-400: #4E9389;  --sf-lead-500: #2E6E64; /* lead */
--sf-lead-600: #255A52;  --sf-lead-700: #1E4841;  --sf-lead-800: #163531;
--sf-lead-900: #0F2320;  --sf-lead: var(--sf-lead-500);
--sf-support:       #C08A2D; /* warm ochre — Wada Yellow-Ochre family, lead's complement */
--sf-surface-0:     #FAF9F5; /* warm cream, never #FFF */
--sf-surface-1:     #F2F0E9;
--sf-surface-2:     #E7E4DA;
--sf-text-primary:  #262721; /* == anchor, 7:1+ on surface-0 */
--sf-text-secondary:#4A4B44;
--sf-text-muted:    #6E6F66;
--sf-success:       #2E7D52;
--sf-warning:       #B8791B;
--sf-danger:        #B23A2E;
```
Dark twin (OKLCH-paired, house): `--sf-surface-0 #1A1B16`, `--sf-surface-1 #232420`,
`--sf-surface-2 #2E2F29`, `--sf-text-primary #F2F0E9`, `--sf-text-secondary #C7C6BC`,
`--sf-text-muted #91928A`; on-dark lead uses `--sf-lead-400 #4E9389`. Re-audit the full
matrix (§D) before shipping the fallback — the house default is pre-verified but any
per-run override re-triggers the audit.
