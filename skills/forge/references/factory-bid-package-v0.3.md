# Seed factory — Prospect Signal → Bid Package (v0.3, verbatim)

This is the proven Level-1 instance from which the forge generalizes. Preserved verbatim per the preserve-the-signal rule. New bid-package runs execute THIS factory; other use cases get their own factory forged from the schema.

---

FACTORY Meta-Prompt — Prospect Signal → Bid Package
Category served: "A prospect signal arrives (text, email, call note) describing a business that might buy our AI-agent services. Produce the research, dashboard, demo plan, and bid that win the work — and leave the factory smarter." Version: 0.3 (seeded by 2026-07-mobile-hvac-lasvegas; generalized against 2026-07-second-fifty-financial) · Example-agnostic: no values from any instance appear below.

Typed input slots (fill at intake; UNKNOWN is a legal value — never invent)

```
PROSPECT_SIGNAL:      str            # verbatim raw signal — always preserve
CORE_DOMAIN:          str            # what the client does (e.g., a trade, a clinic type)
DELIVERY_DOMAIN:      str            # what we'd sell them (e.g., lead-gen via AI agents)
PROOF_CONTEXT:        str|UNKNOWN    # where they already succeed — a metro, a team, a product line
TARGET_CONTEXT:       str            # where results must land — a new market, an org's workflows, a department
RELATIONSHIP_WARMTH:  {cold|warm|hot}
BUDGET_SIGNAL:        str|UNKNOWN    # any spend/revenue evidence, however vague
INCUMBENT:            str|UNKNOWN    # who serves them now + satisfaction level
CHANGE_APPETITE:      {augment|transform|explore}|UNKNOWN   # how much of the buyer's current way of working may change — augmenters buy acceleration + standardization of what exists; transformers buy redesign; explorers buy discovery. Mislabel this and every artifact strikes the wrong note
DEADLINE_SIGNAL:      str|UNKNOWN    # timing pressure in the signal
AMBIGUITIES:          list[str]      # phrases with >1 material reading — flag, don't resolve silently
```

Derived slots (produced by the pipeline, in order)

```
DIGEST:            5 angles         # deal anatomy · economics · meta/category view · risks/unknowns · positioning
RESEARCH_LANES:    2–4 lanes        # functional, not fixed: (1) buyer's world — domain + the context where results land; (2) delivery economics — what the market charges for what we'd sell; (3) delivery infra + gates — stack, compliance/governance; (4) optional buyer-specific (identify the entity, their footprint) — merge lanes when the instance is small
DOSSIERS:          list[file]       # one per lane, written by parallel research subagents, cited + dated
SYNTHESIS:         file             # thesis ¶ + dashboard-ready numbers table + critical-path gates + cost floor + pricing logic + honest flags
DASHBOARD:         file(html)       # single-file, client-facing, interactive; ingests SYNTHESIS numbers
DEMO_PLAN:         file             # the "sample" the prospect can touch (see rule 6)
BID:               file             # proposal draft: scope, definitions/SLA, 3 pricing options, timeline keyed to gates, TBDs flagged
FEEDBACK_ENTRIES:  list             # qualified human feedback → FACTORY/feedback-loop.md
ATOMS:             list             # reusable knowledge extracted for the next instance (benchmarks, gates, templates)
```

Reasoning procedure (how to think, any instance)

1. Preserve the signal, then interrogate it. Quote it verbatim. List every ambiguity with its alternative readings and why each matters materially (a single ambiguous word can hide the best targeting wedge or a legal gate).
2. Digest before researching. Write the 5-angle digest from the signal alone + priors. It generates the research questions; research does not generate itself.
3. Split research by lane and parallelize. One subagent per lane, context-complete prompt, output contract: full dossier written to disk + ≤600-word summary returned. Main agent synthesizes; subagents never synthesize across lanes.
4. Find the critical-path gates first. Every deal touching a new market, a regulator, or someone else's data has gates: licensing, platform verification, compliance registration, security/vendor review, data-access approvals, procurement. The bid timeline must be keyed to gates, never to enthusiasm. Promising results before gates clear is the canonical losing bid.
5. Compute our cost floor before choosing prices. Delivery infra + labor at expected volume. Then price with three shapes: pilot/hybrid (recommend), performance-max, classic retainer — each with contractual definitions of the billable unit and a dispute window.
6. The sample must be touchable. A demo the buyer can interact with (call it, click it) beats any document. Dashboard = proof of transparency; demo = proof of capability.
7. Position against the incumbent's failure modes, not their strengths — especially when the incumbent satisfies the client. Find territory the incumbent doesn't claim (new market, new capability, transparency). And match CHANGE_APPETITE: to an augment-stance buyer, pitch their existing workflow accelerated and their existing outputs standardized — pitch redesign and you become the risk. When a champion is already moving inside the buyer, sell the conversion of individual momentum into an organizational standard (fragmentation is the counter-risk that prices the program).
8. End every run by asking: what did the human correct? what atom does this instance mint? Write both down or the factory didn't learn.

Binding rules

* Every number in SYNTHESIS/DASHBOARD/BID carries a source tag and date; estimates are visibly flagged. No invented facts anywhere client-facing. No invented buyer facts either: entity identification from research stays flagged UNCONFIRMED until a human verifies it.
* Independent citation audit before anything ships client-facing (Stage 3b): a fresh adversarial agent re-verifies every load-bearing claim with linked sources — verdicts VERIFIED / CORROBORATED / ADJUSTED / UNVERIFIED — and all ADJUSTED/UNVERIFIED items are corrected in every artifact. Researcher and auditor are never the same agent.
* UNKNOWN slots surface as explicit discovery questions in DIGEST and TBDs in BID — never silently defaulted.
* DASHBOARD ingests only SYNTHESIS-vetted numbers (research → synthesis → dashboard is one-directional; nothing enters the dashboard un-vetted).
* BID never commits to volumes/CPLs before PROOF: pilot structures carry the calibration burden.
* Compliance findings are dated and rechecked per instance — regulatory facts decay fast.
* Plain language in all client-facing artifacts; internal machinery stays internal.

Output contract (per instance)

```
prospects/<yyyy-mm-slug>/
  00-intake-digest.md      # slots + 5 angles + open questions
  01-research/             # dossiers + SYNTHESIS.md + CITATIONS.md (the Stage-3b audit)
  02-dashboard/index.html
  03-bid/proposal-draft.md
  04-demo/demo-plan.md
```

Run is DONE when: all files exist · gates identified · citations independently audited and corrections applied · 3 pricing options priced above a computed floor (the billable unit — booked appointment, shipped skill, trained seat — defined contractually) · open questions listed for the human · ≥1 atom minted.

Self-improvement loop
After human feedback: (1) log entry in `feedback-loop.md`; (2) trace each correction to the slot/rule/procedure line that allowed it; (3) edit this meta-prompt (bump version, note the edit in the changelog below); (4) re-test the edit mentally against 2–3 other instances of the category so fixes generalize instead of overfitting to the last deal.

Changelog

* v0.3 (2026-07-08): from iteration-1 feedback on the second-fifty instance ("Jack, C-suite, already using Claude; SHOW hands-on delivery; AUGMENT how they already work; standardized team→client outputs"). Added CHANGE_APPETITE typed slot + rule-7 extension (match the stance; champion-momentum → sell standardization against fragmentation). Generalization check: HVAC instance re-typed cleanly (also augment — keep SoCal incumbent, add a Vegas engine); hypothetical explore-stance buyer maps to discovery-weighted programs. Demo doctrine sharpened by example: the touchable sample should enact the buyer's own workflow step, chosen by the sponsor.
* v0.2 (2026-07-08): from iteration-0.5 human feedback. (a) Added Stage-3b independent citation audit as a binding rule — first audit of the HVAC instance found 5 adjusted + 1 unverifiable of 37 claims, all in the "plausible vendor stat" class. (b) Generalized geography-flavored slots (PROOF/TARGET_MARKET → PROOF/TARGET_CONTEXT), made research lanes functional not fixed, widened gate examples to enterprise analogs (vendor review, data-access, procurement) — validated by running the second-fifty-financial instance (delivery domain: AI enablement/training, no geography). (c) Added buyer-entity-identification rule (research IDs stay UNCONFIRMED until human-verified). Generalization check: re-read against a hypothetical third instance (logistics firm, ops-automation bid, cold relationship) — slots and procedure hold. Known untested: cold-relationship prospects; non-US compliance.
* v0.1 (2026-07-08): seeded from the HVAC/Las Vegas instance. Known untested areas: cold-relationship prospects; non-US compliance; non-lead-gen delivery domains (e.g., ops automation bids).
