# Floor-math worksheet — the computable cost floor

`pricing-floor.md` is **internal, never shipped**. It is the one number every shipped price must clear
(`shipped_price ≥ floor × SAFETY_FACTOR`, see `pricing-shapes.md`). This file is the worksheet *spec*:
what lines it contains, how they combine, and how it is stress-tested. Compute it before choosing any
price. Every line demands a **source tag + date** or an explicit `EST` flag with its basis
(`../../forge/references/evidence-rules.md`) — an unsourced cost line is as disqualifying as an unsourced
client-facing number.

## Cost lines (compute at EXPECTED_VOLUME)

Bind `EXPECTED_VOLUME` from SYNTHESIS (the billable-unit volume the pilot/engagement targets). Every
variable line is computed at that volume.

| Line | What it captures | Basis required |
|---|---|---|
| **Delivery infrastructure** | Hosting, model/API usage, data pipelines, per-unit compute at EXPECTED_VOLUME | Vendor pricing pages, dated; usage estimate flagged EST with volume assumption |
| **Labor (by role × hours)** | Each role (delivery, engineering, QA, account) × hours × loaded rate | Loaded rate sourced; hours EST with basis (comparable engagement or task breakdown) |
| **Gate-clearing costs** | One-time costs to pass critical-path gates: security review prep, compliance registration, platform verification, insurance/COI (see `procurement-checklist.md`) | Each gate's cost sourced or EST; tie to the gates named in SYNTHESIS |
| **Tooling** | Per-seat SaaS, licenses, monitoring, the reporting dashboard's run cost | Vendor pricing, dated |
| **Payment / platform fees** | Processor %, platform take rate, FX/wire fees on the expected invoice cadence | Processor's published rate |

## Overhead allocation

```
allocated_overhead = OVERHEAD_RATE × direct_cost_subtotal
OVERHEAD_RATE: float   # firm's non-billable overhead as a fraction of direct cost; sourced from
                       # actuals or flagged EST with basis. Never omit — a floor without overhead is
                       # a floor that loses money on every deal.
```

## Margin of safety

```
floor            = (direct_cost_subtotal + allocated_overhead)
SAFETY_FACTOR    ≥ 1    # raise it when volume or cost uncertainty is high (thin data, new gate,
                        # first engagement in a domain); state the reason for the chosen value.
minimum_price    = floor × SAFETY_FACTOR
```

The margin of safety is *not* profit — it is the buffer against the floor itself being wrong. Profit
is whatever the shipped price clears above `minimum_price`.

## Sensitivity check (volume ±50%)

A floor computed at a single volume point is fragile — per-unit economics move with volume. Recompute
the floor at **0.5 × EXPECTED_VOLUME** and **1.5 × EXPECTED_VOLUME** and record the per-unit floor at
each point. Use the results to:
- set `FLOOR_GUARANTEE` in performance-max (protects fixed cost at the low band),
- set `CAP` (protects against a high-volume spike we cannot staff),
- choose `SAFETY_FACTOR` (wider swing ⇒ higher factor).

If the deal only clears the floor at the optimistic (+50%) volume, it does not clear the floor — price
to the realistic or conservative band.

## Output table format

Emit `pricing-floor.md` with this shape:

```
# pricing-floor.md  (INTERNAL — never shipped)
Deal: <slug>   Expected volume: <V> <units>/<period>   Computed: <yyyy-mm-dd>

| Line                    | Amount | Source / basis                    | EST? |
|-------------------------|--------|-----------------------------------|------|
| Delivery infrastructure |        | [vendor · yyyy-mm-dd]             |      |
| Labor (role×hours)      |        | rate [src]; hours EST (basis)     | EST  |
| Gate-clearing           |        | [per-gate source]                 |      |
| Tooling                 |        | [vendor · yyyy-mm-dd]             |      |
| Payment/platform fees   |        | [processor rate]                  |      |
| Direct subtotal         |        |                                   |      |
| Overhead (RATE×direct)  |        | rate basis                        |      |
| FLOOR                   |        |                                   |      |
| SAFETY_FACTOR           | ×N     | reason                            |      |
| MINIMUM PRICE           |        |                                   |      |

Sensitivity: per-unit floor at 0.5V = __ · 1.0V = __ · 1.5V = __
Every shipped price in proposal-draft.md must be ≥ MINIMUM PRICE.
```

## Spreadsheet output hook

When the `xlsx` skill is installed, also emit `pricing-floor.xlsx` so the numbers recompute as inputs
change: one **Inputs** sheet (volume, rates, hours, SAFETY_FACTOR as editable cells), one **Floor**
sheet with the table above driven by formulas referencing Inputs, and one **Sensitivity** sheet
computing the ±50% band automatically. This keeps the floor a live model, not a snapshot — refined
inputs regenerate the floor rather than being hand-patched. If `xlsx` is not installed, the markdown
table is sufficient; note the option in the run summary.

**Every cost line is sourced or EST-flagged. No exceptions. The floor is the one thing in the whole
bid the buyer never sees and the one thing the whole bid depends on being honest.**
