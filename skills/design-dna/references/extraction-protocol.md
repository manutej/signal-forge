# Extraction protocol — from prospect surfaces to a sourced color set

Mechanical, repeatable, logged. The output of this file is a **tally of candidate colors,
each with provenance**, handed to `harmonization-tree.md`. No color leaves extraction
without a source URL + accessed date. Guessing a "brandish" hex is a refusal condition
(SKILL.md H9).

## Input slots (typed)

```
PROSPECT_URLS:   list[url] | UNKNOWN    # site(s); UNKNOWN triggers the failure ladder
BRAND_ASSETS:    list[path] | none      # user-supplied logos, brand PDF, guideline deck
CLIENT_SLUG:     str                    # for per-client isolation + cache key
PRIOR_TOKENS:    path | none            # existing design/tokens.css for this client (re-extraction)
```

## 1. Fetch surfaces (in priority order)

Fetch and record each; a color's authority depends on where it came from.

1. **Rendered site CSS** — fetch the homepage + one interior page. Pull:
   - CSS custom properties (`--*: #hex / rgb()/ hsl()/ oklch()`) — highest signal, these
     are the brand's own tokens.
   - **Linked stylesheets** — follow every `<link rel="stylesheet">`; brand colors often
     live in a compiled CSS file, not inline.
   - Declared `color`, `background`, `background-color`, `border-color`, `fill`, `stroke`,
     `box-shadow` values.
   - Inline `style="…"` attributes.
2. **SVG logo fills** — the logo is the identity core. Extract `fill`/`stroke` from inline
   SVG, and from linked `.svg` assets referenced in `<img>`/`background`. Record which hexes
   are the *logo mark* vs. *wordmark* vs. *decorative*.
3. **`<meta name="theme-color">`** — the brand's own pick for the browser chrome; strong
   identity signal.
4. **Favicon / `manifest.json`** — `theme_color`, `background_color`, and dominant favicon
   colors. Manifest colors are deliberate brand choices.
5. **Hero / og-image** — if a hero image or `og:image` dominates the brand impression,
   record its 2–3 dominant colors *as described* (do not fabricate exact hexes from a
   raster you cannot sample; note "sampled" vs "approx from description").

If `BRAND_ASSETS` are supplied, they **outrank** the live site (an official brand PDF /
guideline deck is ground truth over incidental CSS).

## 2. Parse-and-tally (frequency × prominence)

Build one row per distinct color. Merge near-duplicates (ΔE ≤ 2, imperceptible) into the
most-authoritative representative. Score each:

```
weight = frequency_factor × prominence_weight
```

**Prominence weights** (where the color appears — this dominates frequency):

| Surface / role                              | Weight |
|---------------------------------------------|:------:|
| Logo mark fill                              |  10    |
| `theme-color` / manifest `theme_color`      |   8    |
| Primary CTA / button background             |   7    |
| Header / nav / footer chrome                |   6    |
| Declared CSS custom property (brand token)  |   6    |
| Link / accent / focus color                 |   4    |
| Section background / surface                |   3    |
| Body text color                             |   2    |
| Incidental border / shadow / one-off        |   1    |

`frequency_factor` = `log2(occurrences + 1)`, so a color used 200× does not bury a logo
color used once. **Prominence outweighs frequency**: a header/CTA/logo hex ranks above a
body-text hex even if the body color appears more often.

Sort by weight, descending. This ranked list is the **candidate set**.

## 3. Identity-core determination

The **identity core** is the 1–3 colors that *are* the brand — the ones a buyer would name.
Rules:

- Take the top of the ranked list, then apply gates:
  - A **logo-mark** hex (weight-10 source) is always in the core if present.
  - `theme-color` and primary-CTA hexes are core candidates.
  - **Neutrals are not identity** — pure/near greys, white, black, and body-text dark are
    structural, not identity. Route them to surfaces/anchor/text, not to `--sf-lead`.
  - Cap the core at **3 chromatic colors**. If >3 survive, keep the highest-weighted
    distinct hues (merge two that are the same hue family).
- Label each core color's *observed role*: `lead-candidate` (dominant brand hue),
  `support-candidate` (secondary), `anchor-candidate` (the brand's deep neutral).
- If the core is a single hue (mono-brand), `--sf-support` is derived in harmonization
  (Wada/Owala neighbor), flagged as *derived, not extracted*, in provenance.

## 4. Provenance record (mandatory, one row per kept color)

Every color that reaches harmonization carries a provenance row, written verbatim into
`design/palette.md`:

```
| hex | role observed | source URL | surface (from §2) | accessed (yyyy-mm-dd) |
```

Example row shape (structure, not a real value):
`| #RRGGBB | lead-candidate (logo mark) | https://…/ | inline SVG logo | 2026-07-08 |`

Derived colors (support from a Wada/Owala neighbor, ramp steps) are recorded as
`derived — <named palette> · <combination name>` in the source column, never as "extracted".
This preserves H8: **every value is either sourced from their materials (cited) or from a
named curated palette (cited)** — nothing invented.

## 5. Failure ladder (when the site path fails)

Run in order; **log each attempt** to `01-research/UNKNOWNS.md` (route: design-dna) and to
`FACTORY/atoms.md` if a new resolving source is found (`type: triage-route`). Mirrors the
auto-triage ladder in `../../forge/references/evidence-rules.md §3`.

1. **Primary site** unreachable/empty → try `www`/non-`www`, `/about`, `/brand`, cached copy.
2. **Social profiles** — LinkedIn/X/Instagram avatar + banner dominant colors (described),
   YouTube channel art. Record as `approx from profile image`.
3. **Brand PDFs / decks** — investor one-pagers, media kits, press pages often state exact
   hex. These are ground truth when found.
4. **App-store listing** — icon + screenshots dominant colors.
5. **House fallback** — if 1–4 yield nothing usable, emit the **CETI house default palette**
   (defined in `harmonization-tree.md §House-fallback`). Log the fallback explicitly:
   `UNKNOWNS.md` row + `tokens.css` header `client: house-fallback` + a line in
   `palette.md`: "No extractable prospect palette; shipped CETI house default." This is a
   logged, legal outcome — **never** a silent guess.

## 6. Scale-native operation (N clients)

- **Cache key**: `CLIENT_SLUG + source-domain + fetch-date`. Store the raw candidate tally
  under `design/.extract-cache/<slug>.json`. A re-run within the **re-extraction cadence**
  (default 90 days, or immediately on a known rebrand) reuses the cache; otherwise re-fetch.
- **Per-client isolation**: extraction for client A never reads client B's cache or tokens.
  The only shared, cross-client asset is the **house-fallback palette** (a constant) and the
  **schema** (`token-schema.md`) — never another client's extracted values.
- **Re-extraction trigger**: a changed `theme-color`, a new logo hash, or a user note
  "they rebranded" invalidates the cache → full re-fetch → new `tokens.css` (values change,
  names/schema do not) → regenerate dependent artifacts (never hand-patch).
- **House-token reuse**: neutrals (surfaces/text/anchor) that the house default already
  solved may be reused across clients *only* when the brand supplies no better value, and
  the reuse is cited as `CETI house default` in provenance.
