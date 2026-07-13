# Ledger protocol — file formats + the discoverability loop

Three files in `FACTORY/`. Two are append-only ledgers; one is the retrieval surface. **The transactional rule governs all of them: no ledger write is complete without the corresponding `INDEX.md` update, in the same act.** A ledger entry that is not in the index is undiscoverable, and undiscoverable knowledge does not compound (pillar 10). Create any missing file with its header block on first use.

## 1. `FACTORY/atoms.md` — append-only atom store

Header, then one atom block per the `atom-schema.md` format, appended in `ATOM-<seq>` order. Never rewrite or delete an atom in place — supersede/archive via its `status` field (append-only preserves the audit trail). Superseded and archived atoms stay in the file; they simply leave the INDEX active buckets.

```
# FACTORY/atoms.md — reusable knowledge atoms
# Append-only. Format: skills/mint-atoms/references/atom-schema.md. Seq is monotonic, never reused.

ATOM-0001 · gate · Stripe platform verification for marketplaces runs 3–6 weeks
  claim: …
  …
```

**Acceptance:** `grep -c '^ATOM-' atoms.md` equals the INDEX active+superseded+archived count. Every block has all required fields. No two active atoms share a `<seq>`.

## 2. `FACTORY/feedback-loop.md` — append-only correction ledger

One dated entry per qualified human correction. Every entry names a **traced line** or an explicit **trace-gap finding** — never a bare complaint (H10).

```
# FACTORY/feedback-loop.md — traced human corrections
# Append-only. Every entry: date · run · artifact · verbatim · traced line · factory edit ref.

## 2026-07-02 · run 2026-06-hvac-acme · artifact:deck
verbatim:     "The tone was too aggressive — these are conservative buyers, dial it back."
traced-line:  factory-bid-package · CHANGE_APPETITE slot read as `transform`; signal supported `augment`.
diff-ref:     forge bumped factory-bid-package v0.3 → v0.4 (changelog 2026-07-02): added mislabeling-cost
              note to CHANGE_APPETITE that augment-buyers reject transform-framed decks.
generalization: re-tested against 2 conservative-vertical variants — held. Not overfit.
atoms-minted: ATOM-0051 (objection-pattern), ATOM-0052 (phrase, negative).

## 2026-07-05 · run 2026-07-logi-nova · artifact:bid
verbatim:     "Just make it better, it feels off."
traced-line:  NONE — untraceable. Logged as trace-gap finding (procedure gap?).
diff-ref:     none — no factory edit on an untraceable vibe (refusal condition).
atoms-minted: ATOM-0058 (trace-gap finding: "'feels off' on bids recurs — candidate for a bid tone rubric").
```

The **diff-ref** points at the forge-executed factory edit — mint-atoms proposes the diff; **forge executes the bump**. A feedback entry whose diff-ref is `none` must state why (untraceable, or edit deferred), never silently omit it.

## 3. `FACTORY/INDEX.md` — the retrieval surface (the discoverability loop)

The index is what makes N atoms findable in O(grep) instead of O(read-the-whole-ledger). It is regenerated/updated on **every** ledger write. It is the file other skills grep at intake.

```
# FACTORY/INDEX.md — retrieval surface. Updated in the same transaction as every atoms.md / feedback-loop.md write.
# Tag legend (controlled): vertical:<name> | artifact:<name> | stage:<name>. New tag values are added here first.

## Atoms by tag
[vertical:field-service]  ATOM-0001, 0042, 0051
[vertical:fintech]        ATOM-0007, 0033
[artifact:pricing-floor]  ATOM-0042, 0033
[stage:hunt]              ATOM-0018, 0051
…

## Atoms by type
benchmark:         0042, 0071
gate:              0001, 0007
objection-pattern: 0051
phrase:            0052(neg)
…

## Atoms by vertical (retrieval entry point — greppable at intake)
field-service:  0001 0018 0042 0051 0052
fintech:        0007 0033
any:            0090

## Factories with current versions
factory-bid-package        v0.4   (last edit 2026-07-02, feedback-loop.md#2026-07-02)
factory-qbr-pack           v0.1   UNTESTED lanes flagged

## Refresh due-dates (soonest first — the refresh queue)
2026-07-28  ATOM-0007 (gate, fintech)      OVERDUE-GATE for any fintech run
2026-09-28  ATOM-0042 (benchmark, field-service)
2026-Q4     ATOM-0051 (objection-pattern)  review

## CONFLICTS (human triage required)
ATOM-0033 ⚔ ATOM-0071 — both claim mid-market fintech ACV, contradicting evidence dates.
```

**Update rules (the transaction):** minting an atom adds it to *by tag*, *by type*, *by vertical*, and (if decay-prone) *refresh due-dates* — all before the write is considered done. A merge updates the merged atom's buckets and removes the absorbed seq. A supersede moves the old seq out of active buckets. A conflict adds a `CONFLICTS` line. A factory bump updates the *factories* section. Skipping any of these is an orphan write (H6 predicate: INDEX atom count must equal `grep -c '^ATOM-' atoms.md` active).

## The retrieval contract for other skills (capture is worthless without this)

At **run intake**, `run-factory` (Stage 0) and `hunt`:

1. **Grep `INDEX.md`** by the run's `VERTICAL` (from the *by vertical* section) intersected with the stage/artifact tags they are about to produce.
2. **First, honor the refresh trigger:** if any pulled atom is OVERDUE in *refresh due-dates*, run its refresh (`refresh-policy.md`) before using it — a run must not build on a stale gate/benchmark.
3. **Load the surviving atoms into the run's digest** and **list them in `prospects/<slug>/00-intake-digest.md` under an `## atoms consulted` block** (atom seq + one-line claim + why loaded). This makes each atom's influence traceable at DONE: mint-atoms Path B step 1 reads this list to see which fired.
4. An atom that shaped an artifact but was never listed is an untraceable influence (defect). An atom that should have been loaded (right vertical + stage) but wasn't is a retrieval defect — log it as a trace-gap finding.

```
## atoms consulted (written at intake by run-factory / hunt)
ATOM-0042 · benchmark · HVAC dispatch lists $180–260/tech/mo — loaded for pricing-floor.
ATOM-0001 · gate · Stripe verification 3–6wk — loaded for critical-path gates.
ATOM-0018 · tell-pattern · legacy-scheduler downtime tell — loaded for hunt.
```

> Wired in v0.2.0: `run-factory` Stage 0 (SKILL stage table + `orchestration-protocol.md` Stage-0 predicate + RUN.md tick) and `hunt` (H3 Frame) now emit and require this `## atoms consulted` block; `factory-schema.md` §7 DONE lists it. The retrieval half of the compounding loop is live.
