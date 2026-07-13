# Lab grammar — backward design as a mechanical procedure

A lab is not "an exercise about X." It is the observable proof that a named capability
now exists in a participant who did not have it this morning. This file is the grammar
that derives a lab from a capability, mechanically, so any two builders produce the same
shape. Backward design order is fixed: **capability → assessment → lab steps.** Never
write steps first; steps written before the assessment always drift into tool-tourism.

## 1. Capability statement format

Every capability is one sentence with four required parts:

> **verb + object + condition + standard**

- **verb** — an observable action (Bloom mid-tier or higher: *build, debug, configure,
  refactor, deploy, diagnose, review*). Banned verbs: *understand, know, learn, be aware,
  appreciate, be familiar with* — none are observable, so none are assessable.
- **object** — the concrete artifact acted on, named in the participant's own stack.
- **condition** — the realistic circumstance ("given a failing pipeline", "from a
  cold repo", "without documentation open").
- **standard** — the bar that says *good enough* ("passes CI", "under 10 minutes",
  "with zero manual retries", "a reviewer would approve").

Example shape (agnostic): *"Configure [object] given [condition] so that [standard]."*
If any of the four parts is missing, the capability is not yet a capability — it is a
topic. Reject it back to the capability-extraction step.

**Tracing rule.** Every capability carries a provenance tag: `→ tell:<id>` or
`→ sponsor-goal:<id>`. A capability with no trace does not enter the kit (it is
someone's favorite topic, not the client's need). See `../../forge/references/evidence-rules.md`.

## 2. Assessment design — the observable proof

Before writing a single step, answer: **what would I watch a participant do to know
they have this capability?** That artifact IS the lab's endpoint. Write it as a
`done-when` predicate — a binary, checkable claim, not a feeling:

- GOOD: "the participant's branch is green in CI and the flaky test no longer appears in
  three consecutive runs."
- BAD: "the participant feels comfortable with the pipeline."

The assessment must exercise the capability's *standard* clause directly. If the
capability says "under 10 minutes" and the assessment has no clock, the assessment is
wrong. One capability → one primary assessment. The lab is the scaffolding that carries
a participant to producing that artifact.

## 3. Lab step derivation

Given capability + assessment, derive the section contract (schema in
`kit-templates.md`). Every lab has, in order:

1. **Setup with explicit prerequisites.** List every prerequisite as a checkable line:
   access granted, tool installed at version X, repo cloned, credential present, prior
   lab completed. Rule: **no lab may depend on unstated access.** A prerequisite the
   client's stack cannot be confirmed to provide → UNKNOWNS + discovery question, never
   assumed present. The setup ends with a `ready-when` predicate ("`tool --version`
   prints ≥ X; you can open the sample repo").

2. **Stepped exercise with checkpoint predicates every ≤10 minutes.** Break the work
   into steps sized so that no participant goes longer than 10 minutes without a
   checkpoint — a `check:` line stating the observable state they should now see ("check:
   the dashboard shows one green node"). Checkpoints are how a facilitator scanning 20
   screens spots the stuck participant before they spiral. A step with no checkpoint
   inside 10 minutes is too big; split it.

3. **"You're done when" criterion.** The assessment predicate from §2, restated as the
   participant's finish line. Binary. This is the single most important line in the lab —
   a lab without it cannot be graded, paced, or self-served.

4. **Stretch goal.** A harder extension for fast finishers so the room never idles while
   the median catches up. Optional to complete; never a prerequisite for the next lab.

5. **Facilitator unstick notes.** A three-column table, one row per known failure:

   | symptom (what the facilitator sees) | likely cause | intervention (what to say/do) |

   Symptom is observable ("red error mentioning auth"), cause is the diagnosis, and
   intervention is the smallest nudge that unblocks without solving it for them. Populate
   from dry-runs and prior deliveries (atoms) — this table is where captured stuck-points
   land (see SKILL.md capture pass).

## 4. The difficulty ladder

Every lab sits at one rung; a module climbs the ladder across its labs:

- **guided** — the participant follows explicit steps; the answer is shown; the skill
  being built is *fluency with the motion*. Use for a brand-new tool or a cold-baseline
  cohort. High checkpoint density.
- **scaffolded** — the steps state *what* to achieve and give partial structure, but the
  participant supplies the *how*. The default rung for most labs. Checkpoints verify
  outcomes, not keystrokes.
- **open** — a goal and a `done-when`, no steps; the participant designs the path.
  This is the assessment of transfer. Use late, once fluency is built. Unstick notes
  matter most here.

Ladder rule: **never open before guided.** A cohort with `SKILL_BASELINE: UNKNOWN`
starts guided until observed pace justifies climbing. Jumping straight to open on an
unverified baseline is a refusal condition (SKILL.md).

## 5. The hands-on ratio and how to verify it arithmetically

Doctrine: **≥60% of contact time is hands-on** (participant doing, not watching). This
is not a vibe — it is a sum.

```
hands_on_minutes = Σ(lab block minutes) + Σ(hands-on portion of demos where
                    participants type along)
total_contact_minutes = agenda end − agenda start − Σ(break minutes)
ratio = hands_on_minutes / total_contact_minutes
```

Verify: compute `ratio` from the agenda block table (`agenda-math.md` gives the block
types and durations). If `ratio < 0.60`, the agenda fails — the fix is *cut demo/frame
minutes or convert a demo to a type-along lab*, never delete a lab to make the arithmetic
easier the wrong way. Record the computed ratio in the agenda header so it is auditable.
Breaks are excluded from the denominator (they are neither hands-on nor lecture); lunch
and debriefs count against the denominator as non-hands-on time.

## 6. Handout self-sufficiency

Each lab must be completable from its handout alone by a participant who missed the live
session (the participant-absence test, SKILL.md). Test predicate: strip the facilitator's
spoken context and ask *does the setup + steps + done-when still get a competent person to
the finished artifact?* If it needs the facilitator's voice to work, the missing context
goes into the handout crib-sheet (`kit-templates.md`), not left implicit.
