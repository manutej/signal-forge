# Scale playbook — portfolio mode

The harness exists to run the factory for **many clients at once**, not one deal at a time. Portfolio mode runs N prospect signals as a batch: each is a fully isolated run with its own directory and ledger, coordinated by one portfolio ledger. Statelessness is mandatory — any session can resume the whole batch from disk.

Trigger: the user pastes several signals, or says "portfolio run", "run these N leads", "batch these prospects". If one signal, run the single-run stage machine and skip this file.

## Per-run isolation (the hard boundary)

Every signal gets its own run tree. **Client data never crosses runs.**

```
prospects/
  2026-07-alpha-slug/     RUN.md · 00-intake-digest.md · 01-research/ · design/ · 02-..07-
  2026-07-bravo-slug/     RUN.md · ...
  2026-07-charlie-slug/   RUN.md · ...
PORTFOLIO.md              # the batch ledger (below)
QUEUE.md                  # the batch input (below)
FACTORY/                  # shared: factories/, atoms.md, feedback-loop.md
```

- A run reads and writes only inside its own `prospects/<slug>/`. A subagent packet names one slug; it cannot reference another run.
- SYNTHESIS, dossiers, tokens, and artifacts are per-run. Two prospects in the same vertical still get independent research and independent audits — a number verified for one is not inherited by another.

## Shared assets policy (what IS shared)

Only **non-client, reusable** assets are shared across the batch, and only these:

- **Vertical priors** — reusable market/benchmark atoms from `FACTORY/atoms.md` (each still carries its own source + date + decay). A prior is a *starting hypothesis for a lane's questions*, never a substitute for that run's cited finding.
- **Template caches** — artifact patterns that have landed (deck sections, pricing-shape phrasings, demo forms) from prior runs' atoms.
- **House tokens** — the CETI chrome layer of `design-rigor.md` (anchor dark, type discipline). The prospect palette layer is always re-extracted per run.

Everything else — every number, tell, entity ID, price — is per-run and re-established from that run's own sources. A shared prior that reaches an artifact must first pass through that run's SYNTHESIS with its own citation and its own Stage-3b verdict.

## Concurrency ceilings and ordering

The bottleneck is research fan-out (many lanes × many runs = many concurrent agents) and orchestrator context. Rules:

- **Stagger research-heavy stages; saturate artifact fan-out.** Stage 2 (research) is expensive and rate-limited — cap it: run at most `K` runs in their Stage-2 fan-out concurrently (default `K = 3`; lower if lanes are timing out). Stage 5 (artifacts) is cheap and independent — let it saturate across all runs that have passed Stage-3b.
- **Order by readiness, not arrival.** Advance whichever runs have a satisfied blocking predicate. A run stuck at Stage-3b (open UNVERIFIED) does not hold up a run ready for Stage-5.
- **Never share a subagent across runs.** Each spawned agent belongs to exactly one run; cross-run reuse would leak client data and break isolation.
- **Orchestrator holds PORTFOLIO.md + at most the active run's SYNTHESIS summary in context.** Every other run lives on disk; swap by re-reading its RUN.md. This is what keeps a 10-run batch from blowing the context budget.

## PORTFOLIO.md ledger

One file, the batch's single pane of glass. A fresh session reads it, then reads each run's RUN.md to resume. Format:

```markdown
# PORTFOLIO  ·  factory: <factory-file>  ·  batch opened <date>  ·  N runs

| Run (slug)          | Stage | Blocking item                         | Next action                    | Owner |
|---------------------|-------|---------------------------------------|--------------------------------|-------|
| 2026-07-alpha-slug  | 5     | dashboard QA: mobile overflow         | regenerate dashboard           | orch  |
| 2026-07-bravo-slug  | 3b    | 2 UNVERIFIED market stats             | regen SYNTHESIS + re-audit     | orch  |
| 2026-07-charlie-slug| 2     | infra lane returned thin (uncited)    | re-spawn infra lane            | orch  |
| 2026-07-delta-slug  | 6     | DONE                                  | report + atoms minted          | —     |

## Concurrency now: 3 runs in Stage-2 fan-out (ceiling K=3) · artifact fan-out open
## Cost so far: see per-run accounting below
```

Update PORTFOLIO.md at every stage transition of every run. It is derived from the runs' RUN.md files — if they disagree, the RUN.md files (verified against their output) win.

## QUEUE.md — the batch input

The batch's raw input, so it too survives a session restart:

```markdown
# QUEUE  ·  batch <date>  ·  factory: <factory-file>
1. [assigned slug: 2026-07-alpha-slug]  <verbatim signal 1>
2. [assigned slug: 2026-07-bravo-slug]  <verbatim signal 2>
...
```

Assign each signal a slug at intake; from then on the slug is its identity everywhere.

## Cross-run learning flush (batch close)

Atoms are minted per run at Stage 6, but the **portfolio-level flush** happens after the batch completes, so learning generalizes instead of overfitting to one deal:

1. Collect every atom minted across the batch into `FACTORY/atoms.md`.
2. **Deduplicate and generalize:** if a benchmark, gate, or template recurred across ≥2 runs, promote it to a vertical prior (mark it reusable, with all its source dates). A single-run atom stays instance-bound and says so.
3. **Route feedback to factory lines:** any human correction during the batch runs through `mint-atoms` — trace it to the slot/rule/procedure line that allowed it, and if it recurred across runs, bump the factory version (via `forge`) with a changelog entry and the generalization check. A cross-run pattern is stronger evidence for a factory edit than a single deal.
4. Record the flush date in `FACTORY/atoms.md` so the next batch starts from the improved priors.

## Cost / effort accounting per run

Track effort so the operator can see where the budget goes and tune ceilings. Append to each RUN.md (and roll up in PORTFOLIO.md):

- **Lanes spawned** (and re-spawns from failures) — the dominant cost driver.
- **Audit rounds** at Stage-3b — extra rounds signal a shaky research pass; a run needing 3+ rounds is a research-quality flag, not just a cost line.
- **Artifacts built** (and regenerations from QA failures).
- **Wall-clock stage transitions** — to spot runs stuck behind a ceiling.

Use the roll-up to tune `K`: if lanes are timing out, lower it; if runs sit idle waiting for the ceiling while agents are available, raise it. The accounting is the feedback that makes the batch faster next time.
