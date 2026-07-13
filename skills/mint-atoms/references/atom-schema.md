# Atom schema — the formal reusable-knowledge unit

An **atom** is the smallest self-contained, greppable, reusable unit of knowledge the factory carries between runs. One insight per atom. Filter hard: a few high-signal atoms beat many noisy ones (pillar 9). If you cannot state the atom in one line and cite where it came from, it is not an atom yet.

## The format

Every atom is a markdown block whose first line is a **greppable header** and whose body is a fixed field set:

```
ATOM-0042 · benchmark · Mid-market HVAC dispatch software lists at $180–260/tech/mo
  claim:        Mid-market field-service dispatch SaaS lists at $180–260 per technician per month.
  evidence:     ServiceTitan + Housecall Pro public pricing pages, captured 2026-06-30.
  applies-to:   [vertical:field-service] [artifact:pricing-floor] [stage:synthesis] — mid-market (20–200 techs) US.
  does-NOT-apply-to: enterprise (>200 techs, custom quotes); non-US; adjacent trades without dispatch.
  recheck:      2026-09-28   # decay-prone: market benchmark, ~90 days
  provenance:   run 2026-06-hvac-acme · feedback n/a
  status:       active       # active | superseded-by ATOM-nnnn | archived | CONFLICT-with ATOM-nnnn
```

- **Header** — `ATOM-<seq> · <type> · <one-line claim>`. `<seq>` is a zero-padded monotonic integer, never reused (archived atoms keep their number). The header alone must convey the claim so `grep '^ATOM-' atoms.md` is a usable table of contents. Every atom is findable this way (H6).
- **claim** — the reusable assertion, full sentence, example-agnostic where possible.
- **evidence / source + date** — where the claim came from and when it was captured. **No atom is minted without both** (H9 refusal). Client-facing numbers keep their source tag per `../../forge/references/evidence-rules.md`.
- **applies-to** — controlled tags (below) + a prose scope. This is what makes the atom retrievable by the right run.
- **does-NOT-apply-to** — the anti-scope. An atom without an anti-scope over-generalizes; naming where it breaks is what keeps run #40 from misapplying run #3's lesson.
- **recheck** — a date, present ONLY for decay-prone types (see `refresh-policy.md`). Its value is mirrored into `INDEX.md` due-dates.
- **provenance** — `run <slug>` (or `runs [<slug>,…]` for portfolio-analytic atoms) and `feedback <ref>` (the `feedback-loop.md` date-line, or `n/a`).
- **status** — lifecycle flag; drives INDEX bucketing and merge/conflict handling.

## The type set (controlled — `type` ∈ this set, extended deliberately)

| type | what it captures | decay-prone? |
|---|---|---|
| `benchmark` | a reusable market number (price, cycle time, conversion rate) — **workshop timing actuals vs. planned are benchmarks** | yes (~90d) |
| `gate` | a critical-path gate (regulator, platform verification, procurement pattern) + how long it really took | yes (~90d; compliance ~30–60d) |
| `template` | an artifact pattern that landed (a deck section, a pricing-shape phrasing, a demo form, a workshop lab) | review ~2 quarters |
| `phrase` | language that moved (or visibly failed) a buyer — negative atoms are atoms | review ~2 quarters |
| `tell-pattern` | a weakness signature + where it hides; feeds future hunts (incl. workshop stuck-points) | review ~2 quarters |
| `triage-route` | a public source that resolved an unknown; feeds the auto-triage ladder | review ~2 quarters |
| `objection-pattern` | a recurring buyer objection + the response that worked | review ~2 quarters |
| `pricing-signal` | a signal that predicted willingness/shape to pay (budget tell, procurement mode) | yes (~90d) |
| `sequence-conversion` | which outreach touch / subject-line variant converted (replied, advanced) per warmth + reader-role; tunes sequence grammar (minted by `account-copy`) | yes (~90d; buyer behavior drifts) |
| `factory-pattern` | a reusable slot-delta, gate shape, or artifact-contract pattern surfaced while forging; consumed by the next forge run (minted by `forge`) | review ~2 quarters |

`sequence-conversion` (from `account-copy` H3 Capture) and `factory-pattern` (from `forge` CAPTURE) are first-class types above — they share this format, tag vocabulary, and ledger. No skill mints a type outside this table.

## Tag vocabulary (controlled list — extend deliberately, never ad-hoc)

Three tag axes, each a bracketed token in `applies-to`. Adding a new tag value is allowed but must be recorded in the INDEX legend so retrieval stays consistent.

- **vertical:** `[vertical:<name>]` — e.g. `field-service`, `healthcare`, `fintech`, `logistics`, `saas`. One or more per atom; `[vertical:any]` for truly cross-vertical atoms.
- **artifact:** `[artifact:<name>]` — the deliverable it informs: `pricing-floor`, `bid`, `deck`, `dashboard`, `demo`, `workshop`, `copy`, `synthesis`, `tells-dossier`.
- **stage:** `[stage:<name>]` — where in the run it fires: `intake`, `digest`, `research`, `hunt`, `synthesis`, `audit`, `artifact`.

A run at intake greps INDEX by `vertical` + expected `stage`/`artifact` tags to pull its relevant atoms (retrieval contract, `ledger-protocol.md`).

## Merge and conflict rules (keep the ledger from bloating as N grows)

Before appending a new atom, grep INDEX for its claim within the same `type` + `vertical`:

- **Same claim, compatible scope → MERGE.** Keep the lower `ATOM-<seq>`, take the **union** of `applies-to`, subtract any newly-learned `does-NOT-apply-to`, and replace `evidence` with the **newest** dated source. Note the merge in a one-line `# merged ATOM-<seq> on <date>` comment. Do not spawn a duplicate.
- **Contradicting claims → KEEP BOTH, flag CONFLICT.** Set both atoms' `status: CONFLICT-with ATOM-nnnn`. Do NOT auto-resolve — a contradiction between two dated evidences is a human-triage item, surfaced in INDEX under a `CONFLICTS` bucket. Resolution (which supersedes which) is a human or a later-dated re-verification during refresh.
- **Same claim, newer evidence, narrower scope → SUPERSEDE.** Mark the old `status: superseded-by ATOM-nnnn`; the new atom carries `# supersedes ATOM-<seq>`. Superseded atoms stay in the ledger (append-only) but drop out of the INDEX active buckets.

## Instance-bound atoms

Most atoms are example-agnostic (that is what makes them reusable). When a lesson genuinely only holds for one client/instance, it is still worth capturing — but its `applies-to` **must say so** explicitly (`instance-bound: run <slug> only`) so retrieval never mis-loads it into a sibling run. An instance-bound atom with no such marker is a defect (H8).
