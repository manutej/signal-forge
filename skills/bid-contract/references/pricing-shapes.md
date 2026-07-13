# Pricing shapes — three typed models

Three shapes, each a **typed pricing model** — not a number, a formula skeleton whose inputs are
bound at run time from the floor (`floor-math-worksheet.md`) and the deal slots. Every shape obeys the
same safety law and every shape names a contractually defined billable unit or unit of value.

## The floor law (applies to all three)

```
shipped_price  ≥  computed_floor × SAFETY_FACTOR
SAFETY_FACTOR:  float ≥ 1  # margin of safety; higher when volume/cost uncertainty is higher
```

If a competitive price cannot clear `floor × SAFETY_FACTOR`, **the scope changes, not the floor** —
descope a row (removing its tell and price line together, preserving the bijection) or move it to a
later phase. Refusing to price below the computed floor is a hard rule (H9). The floor is computed
once per run and is the single number all three shapes reference.

---

## Shape A — Pilot / hybrid (fixed fee + success kicker)

**Model.**
```
price(period)      = FIXED_FEE + KICKER
FIXED_FEE          ≥ floor_pilot × SAFETY_FACTOR    # covers our cost even if the kicker never triggers
KICKER             = KICKER_RATE × qualified_units_above(BASELINE)   # upside, not survival
BASELINE           = the pre-proof level below which no kicker is owed
CONVERSION_TRIGGER = observable event that ends the pilot (e.g., N accepted units delivered)
```

- **Calibration burden is ours.** The fixed fee is sized so we survive the pilot even if the kicker
  pays nothing — because the pilot exists to *produce* the calibration data the kicker later prices
  against. We never ask the buyer to pre-commit volume to fund our learning.
- **Billable unit.** The kicker's unit is defined per `clause-library.md` family 4 with a dispute
  window (family 5) — even though the fixed fee dominates, the kicker still needs a rigorous unit.
- **Buyer profile it fits.** Warm-to-hot relationship; `CHANGE_APPETITE = augment`; a buyer who wants
  shared skin in the game but is not ready to bet the whole budget on unproven volume; proof status =
  not yet proven in *their* context.
- **Failure modes.** (1) Fixed fee set below `floor_pilot` to "win" — then the pilot loses money and
  the kicker can't recover it; refuse this. (2) Baseline set at zero so we owe kicker on units we'd
  deliver anyway — leaks margin. (3) Conversion trigger written as an outcome promise — violates the
  pre-proof rule.
- **Why it is usually recommended.** It carries the calibration burden ourselves (procedure rule 5 in
  `../../forge/references/factory-schema.md`), aligns incentives, and de-risks the buyer's first check.

## Shape B — Performance-max (per-unit price)

**Model.**
```
price(period)   = UNIT_PRICE × qualified_units
UNIT_PRICE      ≥ (floor_per_unit) × SAFETY_FACTOR
qualified_units = units meeting ALL predicates in the Billable-Unit clause, minus exclusions
FLOOR_GUARANTEE : optional minimum monthly fee protecting fixed cost at low volume
CAP             : optional maximum monthly spend protecting the buyer (and our capacity)
```

- **Mandatory clauses.** A per-unit model is invalid without a contractual unit definition
  (`clause-library.md` fam. 4) **and** a dispute window (fam. 5). Both are required, never optional.
- **Fraud / quality gates.** The unit definition must exclude duplicates, test traffic, out-of-spec,
  and fraudulent units, and name the system of record. Without these gates, the buyer disputes every
  invoice and the model collapses.
- **Caps and floors.** `FLOOR_GUARANTEE` protects our fixed cost when volume dips; `CAP` protects the
  buyer's budget and our delivery capacity from runaway volume we can't staff. Size both from the
  ±50% sensitivity band in `floor-math-worksheet.md`.
- **Buyer profile it fits.** A buyer whose value is directly countable, who trusts a logged system of
  record, who wants to pay only for results — and only *after* proof exists (a converted pilot, or a
  proven adjacent context). Often `CHANGE_APPETITE = transform` with a strong budget signal.
- **Failure modes.** (1) Selling performance-max pre-proof — refuse; there is no calibration data to
  price the unit safely. (2) A soft unit definition — every count becomes a fight. (3) No cap — a
  volume spike we can't deliver damages the relationship and blows the floor.

## Shape C — Classic retainer (scope band + review cadence)

**Model.**
```
price(period)   = RETAINER_FEE
RETAINER_FEE    ≥ floor_retainer × SAFETY_FACTOR
SCOPE_BAND      = [committed deliverables .. soft ceiling of effort]   # a band, not a single point
REVIEW_CADENCE  = the recurring deliverable/checkpoint that is the unit of value
OVERAGE_RULE    = how work beyond the band is priced (pre-approved, at a stated rate)
```

- **Unit of value.** With no per-unit billing, the review-cadence deliverable *is* the billable unit
  (`clause-library.md` fam. 9 carries it instead of fam. 4). "Done each period" must still be
  checkable.
- **Overage rule.** The scope band's soft ceiling plus an explicit overage rule prevents unbounded
  scope creep from silently eating margin. Overage is always pre-approved, never assumed.
- **Buyer profile it fits.** Established / warm buyer, predictable ongoing need, `CHANGE_APPETITE =
  augment`, procurement that prefers a stable monthly line item over variable per-unit billing.
- **Failure modes.** (1) A scope band with no ceiling — becomes an all-you-can-eat retainer that
  loses money as the client leans in. (2) No overage rule — every extra request is an awkward
  renegotiation. (3) Retainer priced on a guess rather than the floor at expected effort.

---

## Recommendation logic — decision tree over deal slots

Inputs: `RELATIONSHIP_WARMTH`, `CHANGE_APPETITE`, `BUDGET_SIGNAL`, and **proof status** (is value
already proven in the buyer's own or a directly adjacent context?). Present the recommended shape
first, but **always offer all three** so the buyer chooses their own risk posture.

```
IF proof status = NOT proven in buyer's context:
    → recommend A (Pilot/hybrid).           # never B pre-proof (H9 refusal)
    → offer C as the "predictable budget" alternative.
    → B is shown only as "phase 2, after the pilot converts."

ELSE (value already proven in context):
    IF CHANGE_APPETITE = transform AND BUDGET_SIGNAL strong AND countable value:
        → recommend B (Performance-max) with FLOOR_GUARANTEE + CAP.
        → offer A as lower-variance, C as fixed-budget.
    ELSE IF need is ongoing/predictable AND CHANGE_APPETITE = augment:
        → recommend C (Classic retainer).
        → offer A for a phased start, B if they want pay-for-results.
    ELSE (warm, mixed signals, moderate budget):
        → recommend A (Pilot/hybrid) as the safe default.
        → offer C and B as the other two shapes.

Modifiers:
    RELATIONSHIP_WARMTH = cold      → bias toward A; a cold buyer rarely signs B or a large C first.
    BUDGET_SIGNAL = UNKNOWN         → recommend A; surface a TBD discovery question on budget.
    CHANGE_APPETITE = explore       → A with a discovery-weighted scope band; kicker tied to
                                      learning milestones, not volume.
```

**Every shape, every time:** priced above `floor × SAFETY_FACTOR`, a contractually defined
billable unit or unit of value, a dispute window where units are counted, and the standing caveat that
final terms need the client's attorney. Numbers come from SYNTHESIS and the floor worksheet — this
file supplies the *shape*, never the figures.
