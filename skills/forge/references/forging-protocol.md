# Forging protocol — the step-level derivation

This is the executable procedure the `forge` SKILL.md names. It turns "map a use case to a factory" into mechanical steps. Run it in order; each step names its output. Example-agnostic: it describes moves, never a specific client or category.

## §1 — Intake typing of a use case

Fill the intake record (SKILL.md, H1). Then run three typing checks before any derivation:

1. **Category vs. instance.** Read `USE_CASE_NAME` aloud. If you can point at a single buyer, deal, product, or date, it is an instance — lift the instance value into `SEED_INSTANCES` and re-name the category by the class it belongs to. A factory named for one instance overfits by construction.
2. **Signal typing.** `SIGNAL_TYPE` must name the *event* that starts a run (an inbound note, a renewal date approaching, a launch scheduled), not the deliverable. If signal and deliverable are the same noun, the category is not yet understood — split them.
3. **Recurrence gate.** `RECURRENCE_EVIDENCE` must plausibly cover ≥3 instances. Below that, stop and return to SKILL.md's refusal path. Record the count and its basis (past runs, pipeline, stated intent).

Output of §1: a typed intake record with all three checks passed or an explicit refusal.

## §2 — Nearest-factory retrieval + part-transfer table (the Kan-extension step)

A new factory is a **left Kan extension** along the known factories: assembled from the nearest neighbors' parts, run once, corrected by feedback. Never a blank page, never presented as exact (see `meta-meta-map.md`).

1. **Retrieve.** List existing factories in `FACTORY/factories/` plus the bid-package seed (`factory-bid-package-v0.3.md`). Pick the nearest by family (use `use-case-taxonomy.md` to name the family and its seed). Set `NEAREST_FACTORY`.
2. **Build the part-transfer table.** For each part class, classify the neighbor's part:

| Part class | TRANSFER (verbatim) | ADAPT (named edit) | NEW (no neighbor → `UNTESTED`) |
|---|---|---|---|
| Universal slots | ✓ carry all | rename only if load-bearing | — |
| Use-case slots | rare | most live here | when the family adds a new axis |
| Research lanes | often | merge/split per instance size | new lane for a new gate class |
| Gates | reuse the class | re-date, re-scope | new regulator/platform/process |
| Artifact contract | reuse shapes | reorder/extend per `DELIVERABLE_SET` | new artifact type |
| Binding rules | ✓ all 9, always | never weaken | never add client-facing rules that leak machinery |
| Atoms | pull family atoms | note decay | — |

3. **Mark every NEW part `UNTESTED`** for the changelog. The table IS the derivation's audit trail: a reviewer can see exactly what was inherited and what was invented.

Output of §2: a completed part-transfer table.

## §3 — Slot derivation rules (add / rename / retire)

Start from the universal slot set in `factory-schema.md`. Then:

- **ADD a slot** when a decision axis varies across `VARIANTS_TO_COVER` AND changes at least one artifact's content or structure. A candidate slot that changes nothing downstream is noise — drop it. Every added slot MUST carry a `# mislabeling-cost` comment: one clause naming what breaks in the artifacts if the slot is read wrong (e.g., a stance slot read wrong makes every artifact strike the wrong tone). No comment, no slot.
- **RENAME a slot** only when the current name imports an instance flavor that is not load-bearing (the `PROOF_MARKET → PROOF_CONTEXT` naturality edit). A rename is a promise that the old specificity was never doing work — verify against variants before committing.
- **RETIRE a slot** when no instance in `VARIANTS_TO_COVER` assigns it a meaningful value and no artifact reads it. Retiring is safer than carrying dead slots that invite invented values. Record retirements in the changelog with the reason.
- **Type discipline.** Every slot is `NAME: type # comment`. Enumerations (`{a|b|c}`) beat free strings wherever the axis has known settings — enums make mislabeling visible. `UNKNOWN` is a legal value on any slot that a signal may leave open; never invent to complete a record.

Output of §3: the factory's full typed slot block, universal + use-case-specific, every specific slot commented.

## §4 — Lane derivation rules

Research lanes are functional, not fixed. Derive them from what the factory must establish before synthesis:

- **One lane per independent evidence domain** the artifacts depend on: the buyer's world, delivery economics, delivery infra + gates, and (optional) buyer-specific identification. Add a lane only when its evidence cannot ride inside an existing lane.
- **Merge lanes when the instance is small** — a lane exists to parallelize genuinely independent research, not to pad the count. Two lanes that always cite the same sources are one lane.
- **Every lane names its gate class** if it has one (licensing, platform verification, compliance, procurement, data-access). Gates surface here so the artifact contract can key timelines to them, never to enthusiasm.
- **Lane output contract is fixed:** full dossier to disk, cited + dated; ≤600-word summary returned; subagents never synthesize across lanes.

Output of §4: 2–4 named lanes, each with sources class and gate class.

## §5 — Artifact-contract derivation

Map `DELIVERABLE_SET` and `WIN_CONDITION` onto the output contract:

1. **Each deliverable gets a typed output slot** in the derived-slots block (format named: `file(html)`, `file`, `list`), plus a directory in the output contract.
2. **Specify each artifact measurably** — defer to `factory-schema.md` §6 and `design-rigor.md` for the QA ladder; the factory states format, required sections, and the numeric/structural constraints that make it pass/fail. Adjectives ("polished", "compelling") are not specifications; replace each with a checkable predicate.
3. **The sign-here bijection is mandatory** in every offer-type artifact (bid, deck, one-pager): the tells ↔ scope ↔ price three-column skeleton must be present or reconstructible. A `WIN_CONDITION` of `enable` (workshops, onboarding) substitutes competence-gain evidence for the price column, but the bijection discipline still holds: every scope item traces to a demonstrated need.
4. **Artifacts are monoidal** — independent projections of one SYNTHESIS — so the contract permits parallel fan-out after synthesis is vetted.

Output of §5: the output contract with one typed slot + directory per deliverable.

## §6 — DONE-predicate construction

Build the factory's own DONE predicate from its contract. The predicate is a conjunction of checkable clauses, minimally:

- all contracted files exist;
- gates identified;
- citations independently audited (Stage-3b) and corrections applied;
- pricing shapes priced above a computed floor with contractually defined billable units (omit for non-priced `enable` factories; substitute the competence/acceptance gate);
- sign-here bijection holds;
- unknowns triaged, residual questions listed for the human;
- ≥1 atom minted.

Each clause must be answerable yes/no by inspection — no clause may require judgment words. Add category-specific clauses from `DELIVERABLE_SET` (e.g., a launch-copy factory adds "every claim legal-reviewed and channel-fit-checked").

Output of §6: a DONE predicate that is a checklist, not a paragraph.

## §7 — Changelog seeding

Write the v0.1 changelog entry: date; the `SEED_INSTANCES` it was derived and tested against (named as slugs, not as content); every part marked NEW in §2 listed as `UNTESTED`; the generalization check performed in REVIEW with its result. This entry is the factory's birth certificate and the first node of its `Improve`-endofunctor history. Every later version bump appends; none rewrites.

Output of §7: a complete `Changelog` section, v0.1 populated.
