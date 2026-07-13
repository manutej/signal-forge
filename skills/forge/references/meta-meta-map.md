# The meta-meta map

Internal machinery. Never client-facing. This document is the categorical analysis that determines why every rule in signal-forge exists. When a rule seems arbitrary, trace it here; when editing a factory, check the edit against these invariants.

## Three levels of abstraction

**Level 0 — Runs.** A single deal: one prospect signal in, one artifact bundle out. (Example class: one HVAC company, one bid package.)

**Level 1 — Factories.** A factory is a structure-preserving map (a functor)

```
F : Sig → Del
```

from the category of typed prospect signals to the category of deliverable bundles.

- Objects of `Sig`: partial typed records — slot assignments where `UNKNOWN` is a legal value. Partiality is first-class: a signal with unknowns is a real object, not an error state.
- Morphisms of `Sig`: information refinements — a slot gets filled, an ambiguity gets resolved. Refinement only ever adds information.
- Objects of `Del`: artifact bundles (research, synthesis, dashboard, bid, deck, demo…).
- Morphisms of `Del`: regenerations consistent with a vetted synthesis.

**Functoriality is the law "regenerate, never hand-patch."** If the input refines (`s → s′`), the output must be `F(s′)` — a coherent regeneration — not `F(s)` with edits smeared on top. Hand-patching breaks composition: two successive patches produce an artifact that corresponds to no input at all.

**Level 2 — The forge.** The forge is one level up:

```
Φ : UseCase → Fact
```

`UseCase` is the category of deliverable categories (bid packages, workshop kits, launch copy, QBR packs, onboarding programs…). `Fact` is the category of factories: objects are versioned factory meta-prompts; morphisms are version bumps that preserve the binding invariants. `Φ(bid-package)` = the FACTORY v0.3 seed shipped with this plugin.

A morphism in `UseCase` (one use case specializes or extends another) maps to a natural transformation between factories: a component edit per slot and per pipeline stage, each commuting with the pipeline. This is exactly what the v0.2 → v0.3 seed edit was: renaming `PROOF_MARKET → PROOF_CONTEXT` was a naturality check proving geography was never load-bearing.

## The dictionary: categorical fact → operational rule

| Categorical fact | Operational rule it becomes |
|---|---|
| F is a functor | Refined input ⇒ regenerate output. Never hand-patch a shipped artifact. |
| `Sig` objects are partial records | `UNKNOWN` is legal at intake. Never invent to complete a record. |
| Pipeline is a directed composition | research → synthesis → artifact is one-directional. No artifact ever feeds a number back upstream. |
| SYNTHESIS is a limit (single source of truth) | Every client-facing artifact is a projection of one SYNTHESIS. If two artifacts share a number, that number factors through SYNTHESIS — it never travels artifact-to-artifact. |
| Binding rules are naturality conditions | They must hold at every instance of every factory. A factory edit that violates one is not a morphism in `Fact` — reject it. |
| Artifacts compose monoidally (deck ⊗ demo ⊗ contract) | Artifact skills may fan out in parallel after synthesis is vetted, because each is an independent projection of the same limit. |
| Hunt ⊣ Pitch (an adjunction) | See "the sign-here check" below. |
| New use case = left Kan extension along known use cases | No factory for use case `u`? Assemble the best approximation from the nearest known factories' atoms, gates, and templates; run one instance; let feedback correct. Never start from a blank page, never pretend the extension is exact. |
| Feedback is an endofunctor `Improve : Fact → Fact`; factories are its algebras | Every run ends by applying corrections and bumping the version with a changelog. Kaizen = iterating toward a fixed point. A run that mints no atom and logs no feedback did not complete. |

## The sign-here check (Hunt ⊣ Pitch)

Model two maps:

- `Hunt : Prospect → Gaps` — extract the provable weaknesses (tells) of a prospect.
- `Pitch : Gaps → Offers` — construct the offer elements that resolve gaps.

The adjunction `Pitch ⊣ Hunt` asserts a correspondence:

```
Offers(Pitch(g), o)  ≅  Gaps(g, Hunt(o))
```

Read operationally: **every line item in the offer traces to a demonstrated gap, and every material gap meets a line item.** The "where do I sign?" moment is the buyer perceiving this correspondence as a bijection — no unaddressed tell, no unjustified price line.

Therefore every bid, deck, and one-pager must contain (visibly or as its skeleton) the three-column bijection:

```
TELL (evidenced) ↔ SCOPE ITEM ↔ PRICE LINE
```

An offer element with no tell is padding — cut it or find its tell. A tell with no offer element is money left on the table — extend scope or explicitly defer it ("phase 2"). This table is the single strongest close-rate mechanism in the system.

## Why internal machinery stays internal

The functor `Φ` and everything on this page live in the meta-meta space. Client-facing artifacts are images of these maps — they inherit the discipline without displaying it. A buyer should feel that the bid is complete, the numbers are real, and nothing is padded. They should never see the word "functor." Plain language in every artifact is itself a binding rule.
