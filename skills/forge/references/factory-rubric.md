# Factory rubric — scoring any forged factory

Score every forged (or edited) factory across the 8 dimensions below, each 1–5. Anchors are concrete: a factory earns a level only if it meets that level's described state. The rubric is the REVIEW-stage safety net named in SKILL.md — a factory that misses the bar returns to DO for one re-derivation pass, then is refused.

**Minimum shipping bar:** every dimension ≥ 3, AND dimensions 1 (Example-agnosticity), 4 (Evidence law), and 8 (Plain-language separation) ≥ 4. These three are load-bearing invariants — a mid score there is a defect, not a rough edge. Record the score as `RUBRIC_SCORE: {dimension → level}` plus a one-line justification per dimension.

Score levels in general: **1** absent/broken · **2** present but overfit or shallow · **3** functional, meets the bar · **4** disciplined, generalizes · **5** exemplary, self-improving. Below, each dimension gives the concrete 2 and 4 states — score 3 when between them, 5 when the factory would teach another forger the pattern.

## 1. Example-agnosticity
Does the factory contain zero instance values in slots, procedure, or rules?
- **2:** A client name, metro, product, or price survives somewhere — often smuggled into a slot comment or a procedure step as illustration.
- **4:** No instance value anywhere; every would-be example is expressed as a slot + rule. Seed instances appear only in the changelog, as slugs.
- Below 4 on this dimension fails the bar regardless of other scores.

## 2. Slot typing quality
Are inputs typed, honestly partial, and mislabel-resistant?
- **2:** Slots are free strings; `UNKNOWN` is not offered where signals are routinely silent; use-case slots lack mislabeling-cost comments, so a reader cannot tell what a wrong read costs.
- **4:** Every slot is `NAME: type # comment`; enumerations used wherever the axis has known settings; `UNKNOWN` legal where honest; every use-case-specific slot names what breaks downstream if mistyped.
- **5:** Slot set is minimal-yet-complete — no dead slots, no missing axis that any covered variant needs.

## 3. Gate discipline
Does the factory find the critical path before it prices or promises?
- **2:** Gates are an afterthought or a generic "check compliance"; timelines key to enthusiasm; no lane owns gate discovery.
- **4:** Gate classes named per lane (licensing, platform verification, compliance, procurement, data-access); the artifact contract keys timelines to gates; compliance findings dated and marked for per-instance recheck.
- **5:** New gate classes for the family are flagged `UNTESTED` and seeded as `gate` atoms for the next forge.

## 4. Evidence law
Are the evidence invariants in force, unweakened?
- **2:** Numbers can appear without source/date; no independent Stage-3b audit required; unknowns can be silently defaulted.
- **4:** Every client-facing number sourced+dated or flagged `EST`; Stage-3b adversarial audit is a binding rule with a fresh non-researcher agent; unknowns hit the ledger and the auto-triage ladder before any human; entity IDs stay UNCONFIRMED until verified.
- Below 4 fails the bar. Evidence law is not negotiable per category.

## 5. Artifact spec precision
Is each deliverable specified measurably, with a pass/fail check?
- **2:** Deliverables named with adjectives ("a compelling deck"); no required sections, no numeric/structural constraints, no acceptance test.
- **4:** Each deliverable has a typed output slot, named format, required sections, and checkable constraints; the design-rigor QA ladder applies; the sign-here bijection is mandatory in offer artifacts.
- **5:** Acceptance predicates are answerable by inspection alone — no judgment words survive in the DONE clauses.

## 6. Scale readiness
Can this factory run many instances without divergence, and was it forged as one of many cleanly?
- **2:** Assumes a single run; shared law is copied into the factory (invites drift); no separation of shared vs. per-instance assets.
- **4:** Reuses the shared law by reference; lanes parallelize genuinely independent evidence; artifact fan-out is monoidal (parallel-safe after synthesis); context budget bounded (a run reads its synthesis, not every sibling artifact).
- **5:** Slot-deltas and gates were deduped into shared `factory-pattern` atoms at forge time, so the next factory in the family is cheaper.

## 7. Learning loop
Does the factory get smarter, and can feedback find its cause?
- **2:** No changelog, or a changelog that records edits without tracing them to a line; feedback has nowhere to attach; a run can complete minting no atom.
- **4:** Self-improvement loop present: feedback → traced to the exact slot/rule/procedure line → version bump with changelog → re-tested against 2–3 variants; DONE requires ≥1 atom; edits that weaken a binding rule are rejected.
- **5:** Untraceable feedback is itself logged as a procedure-gap finding; overfit fixes are demoted rather than baked in.

## 8. Plain-language separation
Does the machinery stay internal while artifacts read plainly?
- **2:** Functor/monad/Kan-extension vocabulary or internal slot names could leak into a client-facing artifact; the factory does not separate internal reasoning from client surface.
- **4:** Plain language is a binding rule for every client-facing artifact; the meta-meta machinery lives only in internal files; a buyer would never see a typed-formalism word.
- Below 4 fails the bar — leaked machinery breaks trust and is a hard defect.

## Using the rubric

1. Score all 8 during REVIEW. 2. Compute pass/fail against the bar (all ≥3; dims 1, 4, 8 ≥4). 3. On any miss, re-derive the offending part per `forging-protocol.md` and re-score once. 4. Second miss → refuse and report which dimension the category cannot satisfy (usually a sign the category is too thin or the law would have to bend). 5. Record `RUBRIC_SCORE` in the forge output and reference it in the changelog. An edit (version bump) re-scores only the dimensions the edit touched, but must not drop any other dimension below its prior level — regression is a rejected morphism.
