# Kit templates — typed contract for every artifact in 06-workshop/

Every kit piece has a fixed schema so any two builders produce interchangeable output and
every acceptance checklist (SKILL.md H2) has something concrete to check. These are
contracts, not fill-in-the-blank prose — a piece that omits a required section is not done.
All pieces consume `design/tokens.css`; all numbers obey `../../forge/references/evidence-rules.md`.

## agenda.md — the block table

Header (all computed, all auditable):

```
Module: <name>   Format: in-person|virtual|hybrid   Cohort: N (roles breakdown)
Window: HH:MM–HH:MM   Scheduled: <min>   Slack: <min> (<%>, floor 10%)
Hands-on ratio: <computed> (floor 0.60)
```

Body — one row per block, in time order:

| start | end | min | type | block name | capability served | done-when / outcome |
|---|---|---|---|---|---|---|

- `type` is one of the five (agenda-math §1). `capability served` is blank only for
  frame/break; every lab and debrief names its capability.
- The last three columns make the sign-here bijection visible: block → capability → proof.
- Footer carries the **timebox sum** (must equal Window − Slack) and the **ratio
  computation** spelled out, so the rehearse pass (SKILL.md) can verify by re-adding.

Acceptance: rows sum to scheduled; slack ≥ floor; ratio ≥ 0.60; every lab row has a
non-empty done-when; energy-curve check (hardest lab not post-lunch) noted in footer.

## labs/NN-name.md — the section contract

Fixed sections, in order (derivation in `lab-grammar.md`):

```
# Lab NN — <capability, verb+object+condition+standard>
Rung: guided|scaffolded|open   Solo estimate: <min>   Live budget: <min> (=solo×1.5+overhead)
Traces to: tell:<id> | sponsor-goal:<id>

## Setup (prerequisites)
- [ ] <prerequisite, checkable>            ← every access/tool/version stated
ready-when: <predicate>

## Exercise
1. <step>                                   ← checkpoint ≤ every 10 min
   check: <observable state>
...

## You're done when
<binary done-when predicate>                ← the assessment from lab-grammar §2

## Stretch
<harder extension; never a prerequisite for the next lab>

## Facilitator unstick notes
| symptom | likely cause | intervention |
```

Acceptance: no unstated access; a checkpoint appears within every 10-min span; done-when
is binary; completable from this file alone (participant-absence test).

## facilitator-guide.md — run-of-show

Two required components.

**Minute-by-minute run-of-show** — one row per block, expanded:

| clock | min | block | facilitator says/does | watch-for | fallback if tech fails |
|---|---|---|---|---|---|

`watch-for` is the live signal (blank stares, fast finishers, a common error).
`fallback` is the pre-planned recovery (recorded demo clip, pair-up, skip-to-handout) —
every demo and lab row must have one; improvising a tech failure in front of a cohort is
how a session dies.

**Expected-wrong-answers table** — the teaching gold:

| wrong answer / misconception | what it reveals | the reframe |
|---|---|---|

Populate from prior deliveries (atoms). The reframe is the sentence that turns the wrong
answer into the lesson — not "that's incorrect" but the mental-model fix.

Acceptance: every lab/demo block has a fallback; ≥3 rows in the wrong-answers table per
module; virtual guides additionally script breakout mechanics (agenda-math §5).

## handouts/ — participant reference (self-sufficient)

Two formats, both printable and offline-readable:

- **crib-sheet.md** — the workflow maps + command/prompt reference for the labs. Format:
  task → exact command/prompt → expected result. Dense, scannable, no prose padding. This
  is what carries the absent participant through the lab; the self-sufficiency test
  (lab-grammar §6) is applied here.
- **monday-morning.md** — a one-page checklist of *what to do differently next week* in
  their real work. Each item: the trigger ("next time you hit X"), the new move, and the
  proof it worked. This is the transfer-to-production artifact; it is what the sponsor
  actually bought.

Acceptance: a participant who missed the session completes every lab from the crib-sheet
alone; Monday-morning items are actions, not aspirations, each with a done signal.

## slides — the instructional spine

Built via the `pitch-deck` skill's format machinery (motion-stack HTML default, pptx when
required — see `../../forge/references/design-rigor.md`), but the archetype is
**instructional, not persuasive.** Per module the spine is fixed:

> context (why this matters, one frame) → demo (show the motion) → lab launch (the
> done-when on screen, prerequisites visible) → debrief (the pattern named).

Slides *support* the lab; they are not the workshop. Rule: if a slide isn't setting up a
lab, demoing a motion, or naming a debrief pattern, cut it. No agency-intro decks, no
wall-of-bullets concept dumps (that content belongs in the crib-sheet). Source-tag every
number on the slide it appears on.

Acceptance: slide count ≤ (frames + demos + lab-launches + debriefs); zero
bullet-wall concept slides; every stat sourced; passes design-rigor slop pass.

## followup.md — 30/60/90 reinforcement

Doctrine: a workshop that ends at the last debrief decays; reinforcement is where
capability becomes habit, and it is an account-expansion surface (coordinate with
`account-copy`, 07-copy).

Schema — a table per horizon:

| horizon | reinforcement action | named metric | owner | date |
|---|---|---|---|---|
| 30-day | <check-in / applied-work review> | <measurable> | <role> | <yyyy-mm-dd> |
| 60-day | ... | ... | ... | ... |
| 90-day | ... | ... | ... | ... |

- **Metrics are measurable**, tied to the capabilities (e.g. "median PR review time",
  "labs' pattern applied in N production repos") — never "increased confidence."
- **Owners are named roles**; **dates are real dates**, not "in a month."
- **Escalation path:** the next-engagement-tier ladder (e.g. bootcamp → cohort academy →
  embedded enablement), each rung traced to a fresh tell or an unmet capability, phrased as
  the client's benefit not the seller's upsell. Hand the wording to `account-copy`; this
  file supplies the evidence (which capabilities are still gaps, which metrics justify the
  next tier).

Acceptance: every row has metric + owner + date; escalation rungs trace to tells/gaps;
no vibes-based success criteria.
