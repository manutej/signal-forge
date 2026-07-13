# Wedge scripts — the meeting moment, example-agnostic

A **wedge** is a tell the sponsor can watch happen to their own business in real time. It converts "interesting analysis" into "where do I sign — why didn't we find you sooner." This file gives the reusable *shape* of a wedge script — never a worked example, because the content is always the prospect's own evidence. Selection is governed by `scoring-rubric.md`; this file governs delivery.

A wedge is not an attack. It is a mirror held up respectfully: *here is a thing that is true about your business right now, and here is the cost of it.* Tone tracks `WARMTH` — hotter relationships tolerate a sharper reveal; cold relationships need the setup to earn the right to show the gap.

## The four-part script pattern

Every wedge script has four parts. Keep them in order; keep each short.

### 1. Setup line — earn the right, set the stakes
One sentence that frames *why this matters to them* before anything is shown, so the reveal lands as help, not gotcha. Pattern:

> "You mentioned [buyer's own goal / stated priority] — can I show you one thing on your own [site / listing / funnel] that's quietly working against that?"

The setup names a stake the buyer already owns. It asks permission (never ambush). It points at *their* property, not our cleverness.

### 2. Show-step sequence — the buyer watches it happen
The ordered, literal steps that make the tell appear live, on the prospect's property, in the meeting. Rules for the sequence:

- **The buyer drives when possible.** "Pull up your site on your phone and tap Book Now" beats us narrating — self-observed gaps are undeniable.
- **Fewest steps that reach the reveal.** The opener wedge is <60 seconds (`scoring-rubric.md`). Trim every step that is not the reveal.
- **One reveal per wedge.** If the sequence surfaces two gaps, that is two wedges — do not stack.
- **Each step is reproducible** — it is exactly the `repro-step` from the evidence record, so nothing depends on our machine or our luck. Have the source URL + date ready as the fallback (below).

Pattern:

> "Step 1: search [their head term + city] the way a customer would. Step 2: notice who's above you — [competitor]. Step 3: now open your booking flow and count the taps to actually book."

### 3. Landing sentence — name the cost, once, then stop
One sentence that converts the observed gap into the stake from the setup — usually the severity number, stated plainly and sourced, then silence. Pattern:

> "That gap is roughly [severity, method-stated / EST-flagged] a month — and it's the first thing we'd close."

Rules: state the cost *once*; do not pile on; let the silence do the work. Never mock, never "obviously." The number must be sourced or `EST`-flagged per `../../forge/references/evidence-rules.md` — an invented number here destroys the whole meeting.

### 4. Handoff into the offer bijection
The wedge is the left column of `TELL ↔ SCOPE ITEM ↔ PRICE LINE` (`../../forge/references/meta-meta-map.md`). Land the wedge, then hand to the offer:

> "On the menu, that's [scope item] — and it's the [price line] on the one-pager. Same for the next two things I'll show you."

This makes the buyer *feel* the adjunction: every gap they just watched maps to a line they can buy. Do not hard-close inside the wedge; the wedge earns the close, the offer table delivers it.

## Recovery lines — when a wedge misfires live

Wedges run on live public properties; sometimes the page loads fast today, the competitor slipped a rank, the review got answered last week. Recover with grace — never fake it, never insist on a gap that isn't there right now.

- **The gap is gone / smaller today:** "Good news — looks like you tightened this since our capture on [date]. Here's what it looked like [show the dated screenshot from the evidence record], and here's the next one, which is still live." A resolved gap builds credibility; you dated it, so you are honest.
- **The demo won't reproduce (network, tool down):** fall back to the dated screenshot + URL from the evidence record: "Let me show you the capture — you can re-run this exact search after we talk." Never improvise a substitute gap.
- **The buyer disputes it:** "Fair — let's check it together right now," and re-run the repro-step. If it genuinely doesn't hold, concede immediately and move to the next wedge. One conceded wedge costs less than one defended falsehood.
- **You have fewer live wedges than planned:** pivot to reproducible-on-request tells; do not inflate. Running short is a documented outcome (`NO LIVE WEDGE`), not a reason to fabricate.

## Sequencing the wedge set in the meeting

- **Fastest first.** Open with the sub-60s wedge — momentum before depth.
- **Breadth over obsession.** Prefer wedges from different lanes so the buyer sees a pattern of gaps, not one hobby-horse.
- **Three is the ceiling.** After the third, stop showing and start mapping to the offer table. The goal is the "where do I sign" perception of the bijection, and that arrives from a few undeniable hits plus a clean tells↔scope↔price map — not from an exhaustive teardown.
- **Leave dignity intact.** The dossier and the wedge must survive a leak: factual, respectful, the buyer's own evidence. A humiliated buyer does not sign.

## Capture after the meeting (feeds H10)

Log which wedges landed and which misfired, and why. A wedge that consistently lands for a `VERTICAL` becomes a **template** atom (`FACTORY/atoms.md`); a wedge that misfires becomes a negative atom — negative atoms are atoms. Feed both through `mint-atoms` so the next hunt opens with the strongest, most reliable wedge first.
