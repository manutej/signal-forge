# Scoring rubric — anchored H/M/L, composite, wedge selection

Every evidenced tell gets three grades. Grades are **anchored** — the anchor is what makes two different hunters (or a hunter and an auditor) reach the same score. Never grade a tell that lacks an evidence record; it belongs in quarantine. Refuse to score on vibes.

## Severity — plausible revenue/cost impact if unaddressed

Severity is a money claim, so it must state an **estimation method**. Pick the lightest method that the evidence supports and name it in the row:

- **funnel-loss** — the tell breaks a conversion step; impact ≈ (traffic or inquiry volume) × (step drop-off) × (value per conversion). Use published/estimable volumes; flag every input `EST` with basis.
- **comparative-gap** — the tell is a deficit vs. a named competitor; impact ≈ the share or rating gap expressed against the vertical's known unit economics.
- **remediation-cost** — the tell is an internal drag (manual process, churn); impact ≈ labor hours × loaded rate, from public signals (role counts, stated hours).
- **exposure** — compliance/risk; impact is the bounded downside (fine range, lost eligibility), cited from the regulator source, not invented.

Anchors:
- **H** — plausibly moves a material fraction of revenue or a hard compliance/eligibility outcome; the estimation method yields a number a CFO would flinch at, with sourced inputs.
- **M** — real but bounded cost, or a strong comparative gap without a clean dollar figure; method stated, inputs partly `EST`.
- **L** — cosmetic or marginal; worth noting, unlikely to move a decision alone.

Any dollar figure that reaches a client artifact must survive `../../forge/references/evidence-rules.md` — sourced or flagged `EST` with basis. Severity math stays internal until synthesis vets it.

## Provability — can we demonstrate it, and how live?

This is the axis that separates a wedge from a bullet point. Anchors map to *how the buyer would see it*:

- **H · live-demonstrable** — showable in the meeting on the prospect's own property in real time (their slow page loads while they watch; their competitor outranks them on a live search; their unanswered reviews scroll by). `screenshot-able y` is a strong signal of H.
- **M · reproducible-on-request** — not live-flashy but any observer can re-run the repro-step and see it (a directory record, a page-source tag, a careers-page count).
- **L · documented-only** — evidenced but static or historical; supported by a citation the buyer must take on faith in the moment (a dated review quote, an archived page).

A tell cannot score above its evidence record: no repro-step ⇒ not provable ⇒ not a tell.

## Monetizability — does it map to something we sell?

Grade against `CAPABILITY_MENU`:

- **H · direct capability map** — resolving the tell is a named line on our menu; the scope item writes itself.
- **M · adjacent** — we can address it but it stretches or bundles our offering; note the stretch.
- **L · partner territory / phase-2** — real gap, not ours to fix directly. Mark it honestly; do not pad the offer with it. Honesty here is a close-rate mechanism (`../../forge/references/meta-meta-map.md`: a tell with no offer element is deferred, never faked).

## Composite prioritization rule

Compute a composite to rank tells for the dossier and to feed the sign-here bijection:

```
composite = severity × provability × monetizability   (H=3, M=2, L=1)
```

- Rank the tells table by composite descending. This is the order synthesis reads.
- A tell scoring **L on monetizability** is flagged `phase-2 / partner` regardless of composite — it informs positioning but never becomes a priced line.
- A tell scoring **L on provability** may still appear in the table (evidenced) but is ineligible for the live-wedge list.
- Ties break toward higher provability (demonstrability wins meetings).

Keep the raw three grades in the row *and* the composite — synthesis needs the components, not just the product.

## Wedge-selection algorithm

The live-wedge list is the meeting weapon. Select from the tells table:

1. **Eligibility filter** — keep only tells with provability = H (live-demonstrable). If fewer than 2 qualify, add the highest provability = M tells and note they are reproducible-on-request, not live-flashy.
2. **Rank** the eligible set by `provability × severity` (monetizability is not a wedge criterion — the wedge is about *impact the buyer can feel*, the offer mapping comes later).
3. **Take the top 3, max.** More than three wedges dilutes the meeting; the moment comes from a few undeniable hits, not a barrage.
4. **Speed constraint** — at least one selected wedge must be showable in **<60 seconds** (`seconds-to-show` recorded per wedge). If the top-3 by rank contains no sub-60s wedge, swap the lowest-ranked in for the fastest sub-60s eligible wedge. The opener wedge is always the fastest.
5. **Coverage preference** — when scores tie, prefer wedges from different lanes so the buyer sees breadth, not one obsession.
6. **Absence is a documented outcome** — if fewer than 2 wedges survive, write `NO LIVE WEDGE — [reason]` and treat it as a signal to recheck the funnel and digital-presence lanes (a genuinely wedge-free prospect is rare and usually means a shallow sweep).

Each selected wedge carries into the dossier with the full script from `wedge-scripts.md`, its `seconds-to-show`, and the source URL + date that substantiates it live.

## Scoring hygiene

- Re-grade nothing from memory; scores cite the evidence record.
- If two graders disagree, the anchor language settles it — escalate to the anchor, not to opinion.
- Decay: re-score provability and severity for compliance/market tells if the hunt is more than a few weeks stale before a meeting — rankings and registry facts move.
- Mint a **tell-pattern** atom for any signature that repeatedly scores H composite in a vertical; it becomes a `LANE_PRIORS` entry for future hunts.
