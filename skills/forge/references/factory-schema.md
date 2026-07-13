# Factory schema — what every forged factory must contain

A factory is a versioned, example-agnostic meta-prompt serving one CATEGORY of deliverable ("a prospect signal arrives → produce X that wins the work"). The forge instantiates this schema per use case. No values from any instance may appear in a factory — instances live in runs, factories stay general.

## 1. Header

```
FACTORY Meta-Prompt — <Signal type> → <Deliverable category>
Category served: "<one-sentence category definition>"
Version: 0.1 (seeded by <instance-slug>) · Example-agnostic: no instance values below.
```

## 2. Typed input slots

Filled at intake. `UNKNOWN` is a legal value — never invent. Grammar: `NAME: type # comment`.

Universal slots every factory carries (rename per domain only when the rename is load-bearing):

```
RAW_SIGNAL:          str            # verbatim — always preserve
CORE_DOMAIN:         str            # what the client does
DELIVERY_DOMAIN:     str            # what we'd sell them
PROOF_CONTEXT:       str|UNKNOWN    # where they already succeed
TARGET_CONTEXT:      str            # where results must land
RELATIONSHIP_WARMTH: {cold|warm|hot}
BUDGET_SIGNAL:       str|UNKNOWN
INCUMBENT:           str|UNKNOWN    # who serves them now + satisfaction
CHANGE_APPETITE:     {augment|transform|explore}|UNKNOWN
DEADLINE_SIGNAL:     str|UNKNOWN
AMBIGUITIES:         list[str]      # phrases with >1 material reading — flag, never resolve silently
```

Use-case-specific slots are added by the forge, each typed, each with a comment explaining why mislabeling it changes the artifacts.

## 3. Derived slots (pipeline products, in order)

Every factory derives at minimum:

```
DIGEST:         5 angles       # deal anatomy · economics · meta/category view · risks/unknowns · positioning
RESEARCH_LANES: 2–4 functional lanes  # merge lanes when the instance is small
DOSSIERS:       one file per lane, parallel subagents, cited + dated
TELLS:          evidenced weakness map (see hunt skill) — feeds positioning and the sign-here bijection
SYNTHESIS:      thesis ¶ + numbers table + critical-path gates + cost floor + pricing logic + honest flags
UNKNOWNS:       ledger of what we could not establish + triage route per item
ARTIFACTS:      the use case's deliverables (defined by the forge per category)
FEEDBACK:       qualified human corrections → FACTORY/feedback-loop.md
ATOMS:          reusable knowledge minted for the next instance
```

## 4. Reasoning procedure (adapt wording, keep every step)

1. **Preserve the signal, then interrogate it.** Quote verbatim. List every ambiguity with alternative readings and why each matters materially.
2. **Digest before researching.** The 5-angle digest generates the research questions; research does not generate itself.
3. **Split research by lane and parallelize.** One subagent per lane, context-complete prompt, output contract: full dossier to disk + ≤600-word summary returned. The main agent synthesizes; subagents never synthesize across lanes.
4. **Find the critical-path gates first.** Licensing, platform verification, compliance registration, security/vendor review, data-access approvals, procurement. Timelines key to gates, never to enthusiasm.
5. **Compute the cost floor before choosing prices.** Then price with three shapes: pilot/hybrid (recommend), performance-max, classic retainer — each with a contractually defined billable unit and a dispute window.
6. **The sample must be touchable.** A demo the buyer can call or click beats any document. It should enact the buyer's own workflow step, chosen by the sponsor.
7. **Position against the incumbent's failure modes, not their strengths — and match CHANGE_APPETITE.** Augmenters buy acceleration + standardization of what exists; transformers buy redesign; explorers buy discovery. When a champion is already moving inside the buyer, sell conversion of individual momentum into an organizational standard (fragmentation is the counter-risk that prices the program).
8. **End by learning.** What did the human correct? What atom does this instance mint? Write both down or the factory didn't learn.

## 5. Binding rules (invariants — every factory, every instance)

1. Every client-facing number carries a source tag and date; estimates visibly flagged. No invented facts anywhere client-facing. Entity identifications stay UNCONFIRMED until human-verified.
2. Independent citation audit before anything ships (Stage 3b): a fresh adversarial agent re-verifies every load-bearing claim — verdicts VERIFIED / CORROBORATED / ADJUSTED / UNVERIFIED — and all ADJUSTED/UNVERIFIED items are corrected in every artifact. Researcher and auditor are never the same agent.
3. UNKNOWN slots surface as explicit discovery questions in DIGEST and TBDs in the deliverable — never silently defaulted. Before any unknown reaches a human, run the auto-triage ladder (see evidence-rules.md).
4. Artifacts ingest only SYNTHESIS-vetted numbers. Research → synthesis → artifact is one-directional.
5. Never commit to volumes/outcomes before proof: pilot structures carry the calibration burden.
6. Compliance findings are dated and rechecked per instance — regulatory facts decay fast.
7. Plain language in all client-facing artifacts; internal machinery stays internal.
8. Refined input ⇒ regenerate artifacts. Never hand-patch.
9. Every artifact passes the sign-here check: tells ↔ scope ↔ price is a bijection (see meta-meta-map.md).

## 6. Output contract

```
prospects/<yyyy-mm-slug>/
  RUN.md                       # per-run state ledger: STAGE, BLOCKERS, per-lane status, changelog — the resume anchor (run-factory orchestration-protocol.md §ledger)
  00-intake-digest.md          # slots + 5 angles + open questions + `## atoms consulted` (INDEX retrieval at intake)
  01-research/                 # dossiers, tells-dossier.md, SYNTHESIS.md, CITATIONS.md, UNKNOWNS.md, NEEDS.md
  02-dashboard/index.html
  03-bid/                      # proposal-draft.md, pricing-floor.md, contract-skeleton.md
  04-demo/                     # demo-plan.md + the touchable build
  05-deck/                     # deck (single-file HTML or .pptx)
  06-workshop/                 # when in scope: labs/ (per-exercise), handouts/ (participant materials), followup.md
  07-copy/                     # outreach + account copy; _slot-ledger.md tracks every copy slot's state
  design/                      # tokens.css, palette.md (design-dna output; sf-tokens schema)
```

For **batches / portfolio runs**, two top-level ledgers sit alongside the per-run `prospects/<slug>/` folders and are recognized harness artifacts: `PORTFOLIO.md` (every run's stage, blocking item, next action) and `QUEUE.md` (the pending-signal queue with concurrency state). Full formats in run-factory `../../run-factory/references/scale-playbook.md`.

Factories themselves live in `FACTORY/factories/<use-case>-vX.Y.md`; learning in `FACTORY/feedback-loop.md`, `FACTORY/atoms.md`, and the retrieval surface `FACTORY/INDEX.md`.

## 7. DONE predicate

A run is DONE when: all contracted files exist · gates identified (licensing, platform verification, compliance registration, security/vendor review, data-access approvals, **procurement** — the same set as §4 step 4) · citations independently audited and corrections applied · the atoms consulted at intake are listed in `00-intake-digest.md` under `## atoms consulted` · pricing shapes priced above a computed floor with contractually defined billable units · sign-here bijection holds · unknowns triaged and residual questions listed for the human · ≥1 atom minted.

**Win-condition-typed clauses.** The pricing/floor clause above is conditional on the factory's win-condition type. A **`win`-type** factory (bids, proposals — the deliverable is chosen over a competitor) requires priced options above the computed floor as stated. An **`enable`-type** factory (onboarding, workshops, enablement — the deliverable succeeds by making the client competent, not by beating a rival) **replaces the pricing/floor clause with a competence/acceptance gate**: the participant/acceptance criteria defined up front are met and signed off. Every other clause holds for both types.

## 8. Self-improvement loop

After human feedback: (1) log entry in `FACTORY/feedback-loop.md`; (2) trace each correction to the slot/rule/procedure line that allowed it; (3) edit the factory (bump version, changelog entry); (4) re-test the edit mentally against 2–3 other instances of the category so fixes generalize instead of overfitting to the last deal.

## 9. Changelog

Every version bump records: date, feedback source, what changed, and the generalization check performed.
