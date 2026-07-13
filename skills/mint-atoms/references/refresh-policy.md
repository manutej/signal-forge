# Refresh policy — rot maintenance and portfolio analytics

Atoms decay. A benchmark from two quarters ago, a compliance gate from before a rule change, a phrase that stopped landing — an unrefreshed ledger silently poisons every run that retrieves from it. Refresh is the corrective endofunctor on the knowledge store: on a cadence, decide for each due atom whether to **keep, update, replace, or archive** (pillar 11). Surface corrections most prominently; flag stale and low-confidence items.

## Decay classes (drive the `recheck` field and the INDEX refresh queue)

| class | atom types | recheck interval | why |
|---|---|---|---|
| market benchmarks | `benchmark`, `pricing-signal` | ~90 days | prices, cycle times, conversion rates drift each quarter |
| compliance / regulatory | `gate` (regulatory), compliance findings | ~30–60 days | regulatory facts decay fast (`factory-schema.md` binding rule 6) |
| platform gates | `gate` (platform verification, procurement) | ~90 days | platform onboarding rules and SLAs change quietly |
| templates / phrases | `template`, `phrase` | ~2 quarters (review) | messaging fatigues; a phrase that landed can go stale |
| tell / objection / triage patterns | `tell-pattern`, `objection-pattern`, `triage-route` | ~2 quarters (review) | buyer behavior and public-source availability shift slowly |

Only decay-prone atoms carry a `recheck:<date>`; that date is mirrored into `INDEX.md`'s *refresh due-dates* queue when the atom is minted, and advanced when it is refreshed.

## The refresh pass procedure (per due atom)

For each atom at or past its `recheck` date:

1. **Re-verify against sources.** Re-open the atom's `evidence` source (or a fresh equivalent) and check the claim still holds, with today's date.
2. **Decide and act, with a dated note (append-only — never blank-overwrite):**
   - **keep** — still true. Advance `recheck` to today + interval; add `# reverified <date>, unchanged`.
   - **update** — true but the number/timeline moved. Edit `claim` + `evidence` to the new dated source, advance `recheck`, add `# updated <date>: was <old>, now <new>`.
   - **replace** — superseded by a materially different finding. Mint a new atom that `supersedes` this one (per `atom-schema.md`); set this one `status: superseded-by ATOM-nnnn`.
   - **archive** — no longer applicable (market gone, rule repealed, platform sunset). Set `status: archived`, add `# archived <date>: <reason>`. It leaves the INDEX active buckets but stays in the ledger.
3. **Update INDEX in the same transaction** — advance or remove the due-date, move seqs between active/superseded/archived buckets. A refreshed atom whose INDEX due-date wasn't advanced is a defect.

## Cadence trigger (when the pass runs)

- **Vertical-gated, at run intake (the just-in-time sweep):** before any run in a vertical, `run-factory`/`hunt` check the INDEX refresh queue for that vertical; any OVERDUE atom that would be retrieved is refreshed **before** it is loaded (retrieval contract step 2, `ledger-protocol.md`). A run must never build on a stale gate or benchmark.
- **Portfolio-wide, monthly (the full sweep):** `TRIGGER=refresh-cadence` walks the entire *refresh due-dates* queue soonest-first and refreshes everything due. This is also the natural moment to run portfolio analytics (below).

## Portfolio analytics (batch-rollup — win/loss pattern extraction)

On `TRIGGER=batch-rollup` (or during the monthly sweep across ≥N closed runs), mine cross-run patterns and **mint each conclusion as its own atom with the runs as evidence** — an analytic conclusion is a first-class atom, not a report paragraph:

- **Which wedges converted** — across runs, which `tell-pattern`→scope wedges preceded a win vs. a loss → mint a `tell-pattern` or `template` atom (`applies-to` the vertical(s), evidence = the run slugs).
- **Which pricing shapes won** — pilot/hybrid vs. performance-max vs. retainer: which shape closed, by vertical and change-appetite → mint a `pricing-signal` atom.
- **Which objections recurred** — objections that surfaced across multiple runs and the responses that worked → mint an `objection-pattern` atom.
- **Retrieval effectiveness** — atoms that were loaded (per `00-intake-digest.md` "atoms consulted") but never fired across many runs are demotion/archive candidates; atoms that should have existed but were minted late are a signal to capture earlier.

Each analytic atom's `provenance` uses `runs [<slug>,<slug>,…]` and its `evidence` names the win/loss counts observed. These are the atoms that make run #40 sharper than run #1: they encode not one deal's lesson but the shape of the whole portfolio's wins.

## Acceptance (refresh trigger DONE)

- Every atom at/past its `recheck` date has a dated keep/update/replace/archive verdict.
- Every verdict advanced or cleared its INDEX due-date in the same transaction.
- No decay-prone atom remains in an active INDEX bucket while OVERDUE and unreviewed.
- For batch-rollup: each cross-run conclusion is a minted atom with runs-as-evidence, not loose prose.
