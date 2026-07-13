# Orchestration protocol — the stage machine as executable spec

This is the binding execution spec for one factory run. The SKILL.md summarizes it; this file governs. Every stage below is a state with a typed input, a typed output written to a known path, a named executor, and a **blocking predicate** — a checkable boolean that must be true, verified against the output file, before the machine advances. Predicates are checked, never assumed.

## Stage table

Paths are relative to `prospects/<slug>/`. "orchestrator" = the main run-factory agent; "subagent" = a spawned fresh agent given a context-complete packet (see `subagent-prompts.md`); "fresh auditor" = a spawned agent that has never touched this run's research.

| # | Stage | Inputs | Output (path) | Executor | Blocking predicate (verify against the file) |
|---|---|---|---|---|---|
| 0 | Intake | RAW_SIGNAL, `FACTORY/INDEX.md` | `00-intake-digest.md` (incl. `## atoms consulted`) | orchestrator | Signal quoted verbatim at top; every input slot has a value or `UNKNOWN`; every AMBIGUITY listed with ≥2 readings + why it matters; no invented values; **`FACTORY/INDEX.md` queried** by `VERTICAL` + expected use-case/stage tags and a `## atoms consulted` block written to the digest — the block MUST exist (an empty block is legal only when INDEX is empty or yields no match); any OVERDUE atom refreshed before use (mint-atoms `refresh-policy.md`) |
| 1 | Digest | slots | `00-intake-digest.md` (append) | orchestrator | 5 angles present (deal anatomy · economics · meta/category · risks/unknowns · positioning); a numbered research-question list derived from the angles; UNKNOWN slots restated as discovery questions |
| 2 | Research + hunt | slots, digest, lane questions | `01-research/<lane>.md` (one per lane) + `01-research/tells-dossier.md` | parallel subagents (one per lane) + `hunt` skill as its own lane | Every spawned lane returned a dossier file + a ≤600-word summary; every dossier is cited + dated per evidence-rules; hunt dossier has ≥2 live-demonstrable wedges OR an explicit "none found, sweep re-run" note; no cross-lane synthesis in any dossier |
| 3 | Synthesis | all dossiers + tells-dossier (summaries in context; full files on disk) | `01-research/SYNTHESIS.md`, `UNKNOWNS.md`, `NEEDS.md` | orchestrator | Thesis ¶; numbers table where every row is source-tagged + dated (EST flagged with basis); critical-path gates listed; cost floor computed; 3 pricing shapes each above floor with a defined billable unit + dispute window; UNKNOWNS run through the auto-triage ladder, residuals routed |
| 3b | Citation audit | SYNTHESIS + tells-dossier + CITATIONS links | `01-research/CITATIONS.md` | **fresh auditor** (never a lane researcher) | Every load-bearing claim carries a verdict VERIFIED/CORROBORATED/ADJUSTED/UNVERIFIED in a dated audit block; every ADJUSTED/UNVERIFIED item has been corrected by **regenerating** the affected SYNTHESIS content (not hand-patched); post-audit SYNTHESIS re-passes Stage-3 predicate |
| 4 | Design DNA | prospect public surfaces | `design/tokens.css`, `design/palette.md` | `design-dna` skill | tokens.css emitted with color/type/spacing/radius tokens; every FG/BG pair ≥ WCAG 2.2 AA (or a logged CETI-house fallback with reason in UNKNOWNS.md); palette.md cites each color's source URL + date |
| 5 | Artifact fan-out | SYNTHESIS (vetted), tokens.css, factory artifact contract | `02-dashboard/` … `07-copy/` (per contract) | parallel artifact skills (one packet each) | Each artifact exists at its contracted path AND passes its acceptance checklist below AND the design-rigor QA ladder; tells↔scope↔price bijection intact across bid/deck/dashboard |
| 6 | DONE + learning | full run | `FACTORY/atoms.md` (append), user report | orchestrator | Factory DONE predicate true (`factory-schema.md` §7); RUN.md every line ticked; ≥1 atom minted; report delivered |

### Stage-0 retrieval (the `## atoms consulted` block)

Intake is also the retrieval half of the compounding loop (mint-atoms `ledger-protocol.md`, `atom-schema.md`). Before deriving the digest, the orchestrator:

1. **Greps `FACTORY/INDEX.md`** by the run's `VERTICAL` (the *by vertical* entry point) intersected with the use-case/stage/artifact tags this run will produce.
2. **Honors the refresh trigger:** any pulled atom that is OVERDUE in the INDEX due-dates is refreshed (`refresh-policy.md`) before use — a run never builds on a stale gate/benchmark.
3. **Writes an `## atoms consulted` block** into `00-intake-digest.md` — one line per loaded atom (`ATOM-seq · type · one-line claim — why loaded`). The block is mandatory; when INDEX is empty or nothing matches, write the header with an explicit `(none — INDEX empty / no match for <vertical>)` line so the predicate still passes. This makes each atom's influence traceable at Stage 6 (mint-atoms Path B step 1 reads it). An atom that shaped an artifact but was never listed is an untraceable-influence defect; an atom that should have loaded but did not is a retrieval defect, logged to NEEDS.

### Artifact acceptance checklists (Stage 5 sub-predicates)

Each artifact skill receives its checklist in its handoff packet (`subagent-prompts.md`). An artifact that misses a box is not accepted — regenerate, do not ship.

- **Dashboard** (`02-dashboard/index.html`): single-file, opens offline, zero console errors; every number traces to a SYNTHESIS row; mobile-readable at 380px; uses `design/tokens.css`; the tells↔scope↔price story is reconstructable.
- **Bid** (`03-bid/`): proposal-draft + pricing-floor + contract-skeleton; 3 pricing shapes above the computed floor; billable unit defined contractually; timeline keyed to gates, not enthusiasm; every UNKNOWN surfaced as a flagged TBD; bijection table present or reconstructible.
- **Demo** (`04-demo/`): demo-plan + the touchable build; enacts one buyer workflow step chosen by the sponsor; no invented data in the demo surface.
- **Deck** (`05-deck/`): every claim numbered and source-tagged; bijection visible; plain language; palette-coherent with tokens.
- **Workshop / Copy** (`06-`, `07-`): only when the factory contract includes them; each holds the evidence + plain-language + one-directional rules.

## Parallelism map

```
0 → 1 → 2 ⇉ → 3 → 3b → 4 → 5 ⇉ → 6
        │                    │
   fan-out: lanes       fan-out: artifacts
```

- **Sequential edges (0→1, 1→2, 2→3, 3→3b, 3b→4, 4→5, 5→6):** each consumes the prior stage's typed output. 3→3b is sequential *and* adversarial: the auditor must see a finished SYNTHESIS. 3b→5 is the hard gate — **artifacts refuse to start until the audit passes and corrections are regenerated**, because Stage 5 ingests only vetted numbers (one-directional flow).
- **Stage 2 fan-out:** research lanes are independent (each answers disjoint questions from its own sources) and the hunt sweep is independent of them. Spawn all of them in a **single message with multiple Agent calls** so they run concurrently. They never read each other; the orchestrator alone synthesizes at Stage 3.
- **Stage 5 fan-out:** each artifact is an independent projection of the single SYNTHESIS (the "SYNTHESIS is a limit" invariant, `meta-meta-map.md`). Because no artifact feeds another, they build concurrently. The only cross-artifact check — the bijection — is verified by the orchestrator after fan-in.
- **Never** parallelize across a sequential edge (e.g., starting an artifact while synthesis is unfinished) and **never** serialize a fan-out (running lanes one at a time wastes the harness).

## Context-budget rules

The orchestrator is a scheduler, not a warehouse. It must stay light enough to run long batches.

- **Full dossiers never enter orchestrator context.** Subagents write dossiers to disk and return only a ≤600-word summary. The orchestrator holds summaries; it re-reads a full dossier from disk only when a specific Stage-3 synthesis decision needs a detail.
- **SYNTHESIS is the working set.** After Stage 3, the orchestrator carries SYNTHESIS + the ledger; dossiers are on disk, retrievable by path.
- **Artifact builders receive paths, not pasted content.** A handoff packet names the SYNTHESIS path, the tokens path, and the contract — the builder reads what it needs. This keeps the orchestrator's context flat across many artifacts and many runs.
- **Portfolio mode holds only PORTFOLIO.md + the active run's summary in context** — every other run is on disk (see `scale-playbook.md`).

## Failure and retry policy

- **Lane timeout / no return:** if a Stage-2 subagent does not return, re-spawn it once with the same packet. If it fails twice, mark the lane `FAILED` in RUN.md, write a stub dossier noting the gap, route the lane's questions to NEEDS.md, and proceed to Stage 3 only if the surviving lanes still satisfy the thesis; otherwise block.
- **Partial dossier** (returned but thin / uncited): reject it — a dossier missing citations fails the Stage-2 predicate. Re-spawn with an explicit note of what was missing. Never launder an uncited dossier into synthesis.
- **Audit-failure loop:** if Stage-3b returns UNVERIFIED items, regenerate the affected SYNTHESIS content and **re-run Stage-3b on the changed claims** (a fresh auditor again). Repeat until zero UNVERIFIED remain or the claim is removed and its dependent artifact scope cut. Do not ship around an UNVERIFIED claim.
- **Artifact QA failure:** an artifact that misses its checklist is regenerated from SYNTHESIS, not patched. If it fails twice, block Stage 6 and escalate the specific failing box to the human.
- **Every failure updates RUN.md** with the blocker and the chosen route before any escalation.

## RUN.md ledger format

One `RUN.md` per run, at `prospects/<slug>/RUN.md`. It is the resume anchor: a fresh session reads it, **re-verifies the last-ticked predicate against its file**, and continues from the first unsatisfied predicate. A tick means "predicate checked against output," never "attempted."

```markdown
# RUN <slug>  ·  factory: <factory-file>  ·  opened <date>
STAGE: 3b            # current stage
AUDIT_STATUS: pending
BLOCKERS:
  - <predicate that is failing, and the file it is checked against>

## Stage ledger  (tick = predicate verified against the named file)
- [x] 0 Intake        → 00-intake-digest.md         (slots+ambiguities+atoms-consulted verified <date>)
- [x] 1 Digest        → 00-intake-digest.md          (5 angles + questions verified)
- [x] 2 Research+hunt → 01-research/*.md             lanes: buyer-world ✓ · econ ✓ · infra ✓ · hunt ✓
- [x] 3 Synthesis     → 01-research/SYNTHESIS.md      (floor+3 shapes verified)
- [ ] 3b Audit        → 01-research/CITATIONS.md      (2 UNVERIFIED open — regen in progress)
- [ ] 4 Design DNA    → design/tokens.css
- [ ] 5 Artifacts     → 02..07                        dashboard ☐ · bid ☐ · demo ☐ · deck ☐
- [ ] 6 DONE+learning → FACTORY/atoms.md

## Lane status
buyer-world: returned · econ: returned · infra: returned · hunt: returned (3 wedges)

## Changelog / refinements
- <date> <what refined> → regenerated <which artifacts>
```
