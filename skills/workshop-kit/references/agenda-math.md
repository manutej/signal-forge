# Agenda math — timebox arithmetic that actually sums

Overstuffed agendas are the canonical workshop failure: the facilitator runs 40 minutes
long by mid-morning, cuts the debrief to catch up, and participants leave having watched
instead of done. This file makes the agenda a **sum you can check**, not a wish. Every
number here is arithmetic the builder performs and records in the agenda header.

## 1. Block types

An agenda is a sequence of typed blocks. Five types, nothing else:

| block | purpose | counts as hands-on? | counts in break denominator? |
|---|---|---|---|
| **frame** | context, why-this-matters, concept | no | no (contact time) |
| **demo** | facilitator shows the motion | only the type-along portion | no |
| **lab** | participants build (see lab-grammar) | yes | no |
| **debrief** | surface what happened, name the pattern | no | no |
| **break** | rest, buffer, overflow absorption | no | yes (excluded from ratio denominator) |

Frame and debrief are the *thinking* around the *doing*. Cutting them to save time is
how a workshop becomes a screencast — see the cut protocol (§6).

## 2. Duration formulas

Durations are computed, not guessed. `N` = cohort size (sum of AUDIENCE_ROLES counts).

- **frame:** fixed by content; cap any single frame block at 20 min (attention decays).
  If a concept needs more, split it and interleave a lab.
- **demo:** demo_minutes = presenter_walkthrough + type_along. Keep total ≤ 15 min per
  demo; longer and the room stops absorbing.
- **lab:** the load-bearing formula. A lab's live time is never the solo-expert estimate.

  ```
  lab_minutes = solo_estimate × 1.5 + checkpoint_overhead
  checkpoint_overhead = (number_of_checkpoints) × 1.5 min      # scanning + unsticking
  ```

  The ×1.5 absorbs the gap between the expert who wrote it and a cold participant. For
  a guided-rung lab on an unknown baseline, use ×2.0. Round up to the nearest 5 min.

- **debrief:** debrief scales with cohort size, because more people = more experiences to
  surface and more hands up.

  ```
  debrief_minutes = 5 + ceil(N / 6) × 2
  ```

  (N=6 → ~7 min; N=18 → ~11 min; N=30 → ~15 min.) Cap at 20; above ~24 people, run
  debrief in table groups reporting one insight each rather than open-floor.

- **break:** minimum 10 min mid-morning and mid-afternoon; 45–60 min lunch. Non-negotiable
  (§6).

## 3. The 10% slack rule

After summing every block, the agenda must fit the day **with ≥10% of contact time held
as unscheduled slack** — distributed as buffer inside breaks and a "flex" tail before
each break. Labs run long; the slack is where "long" goes. Compute:

```
scheduled = Σ(all block minutes)
window = session_end − session_start
slack = window − scheduled
require: slack ≥ 0.10 × (window − Σ break minutes)
```

If `slack` is negative or below the floor, the agenda is over-packed → run the cut
protocol (§6). An agenda that sums to exactly the window has no slack and *will* overrun.

## 4. Energy curve placement

Human attention is not flat across a day; place blocks against the curve:

- **Hard labs (open rung, highest cognitive load) go in the mid-morning peak** —
  after the first frame, before the pre-lunch dip. **Never schedule the hardest lab in the
  post-lunch trough** (roughly first 45 min after lunch); put a demo or a lighter
  scaffolded lab there while blood sugar recovers.
- **Frame-heavy / conceptual blocks** early, while attention is fresh.
- **Debrief and synthesis** land well late-afternoon (reflection suits lower energy).
- **First 15 minutes** are logistics + a fast win (a guided micro-lab that ends in a
  green check), never a 30-slide context deck — earn momentum before spending attention.

## 5. Virtual and hybrid deltas

Virtual is not the in-person agenda over video. Apply these deltas:

- **Shorter blocks:** cap frame at 12 min, demo at 10 min; screen fatigue is real.
- **More, shorter breaks:** a 5-min break every ~50 min in addition to the long breaks.
- **Lab time +15%:** breakout-room transitions, screen-share setup, and "you're on mute"
  friction all cost minutes the in-person room doesn't pay.
- **Breakout mechanics are scripted:** state group size, who shares screen, the
  `done-when`, and the return signal — written in the facilitator guide, because you can't
  read the room to improvise it.
- **Preflight block (before the agenda starts):** camera/mic/tooling check, access
  confirmed, breakout test. A failed preflight is a lab that never happens. Budget 15 min
  and a named tech co-host for N > 12.
- **Hybrid:** treat remote participants as a virtual cohort with their own breakout
  facilitator; never let them be spectators to an in-room lab. If you cannot staff a
  remote facilitator, say so as a constraint, don't paper over it.

## 6. The cut protocol — when content exceeds time

When the sum overruns the window, cut in this fixed priority. **Cut content; never cut
breaks or debriefs** (those are what make the doing stick and what keep the room
functional):

1. **Cut a frame block** → move its content to a handout crib-sheet; open the next lab
   with a two-sentence framing instead.
2. **Cut or shorten a demo** → convert to a recorded clip linked in the handout, or fold
   the demo into the lab's guided first step.
3. **Downgrade a lab's rung** (open → scaffolded → guided) to shrink its estimate, or move
   the stretch goal to the handout as "after the workshop."
4. **Drop a whole capability** → only if 1–3 don't clear the overrun. Dropping a
   capability is a scope decision: log it, tell the sponsor, and move it to the follow-up
   plan — never silently thin a lab into a demo to fake coverage.

Never, under overrun pressure: delete a break, compress lunch below 45 min, or delete a
debrief. Those cuts are the ones that convert a workshop back into a webinar. Record every
cut in the agenda changelog so the next delivery of this module inherits the tuning.
