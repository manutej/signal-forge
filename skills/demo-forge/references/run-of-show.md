# Run-of-show — the meeting execution template

The demo artifact is half the weapon; the run-of-show is the other half. A brilliant build fumbled in the room converts no one. This is the typed script for the 3 minutes the demo owns. Fill every slot into `demo-plan.md`; execute it end-to-end in rehearsal before shipping (an unrehearsed demo is a refusal condition).

## Typed slots (fill for this run)

```
OPERATOR:      who drives the artifact (usually us).
SPONSOR:       our champion in the room who set this up.
ROOM:          who else is present + the likely skeptic (name the role that will object).
DEVICE:        primary + second device (offline copy loaded on both).
CONTEXT:       in-room | remote | async-link (from MEETING_CONTEXT).
WEDGE:         the one tell this demo attacks (from SYNTHESIS).
PAYOFF_BEAT:   the exact moment the wow lands (from demo-specs.md), target ≤40s in.
```

## The 3-minute arc (the spine)

1. **Setup line (≤2 sentences, ≤15s).** Frame their current pain in their words, then hand off to action. "Today an inquiry sits in the queue for hours. Watch — send one yourself." No preamble, no agency intro, no feature tour. Earn the next 3 minutes by spending none.
2. **Buyer ACTS (the core).** The buyer clicks/types/calls — their hands, their step. The operator is silent here; let them do it. If remote, narrate only the one instruction. Watching is not touching; if the buyer doesn't act, the demo failed its own contract.
3. **Payoff lands (`PAYOFF_BEAT`, ≤40s from the action).** The instant answer, the assembled quote, the agent's reply. Stop talking and let it register — a beat of silence is the payoff's amplifier.
4. **The one landing sentence.** A single, pre-written sentence that names what they just felt, in outcome terms: "That inquiry answered itself in nine seconds — that's every after-hours lead your competitor is losing." One sentence. Rehearse it verbatim; do not improvise it live.
5. **Bridge to the offer bijection (≤10s).** Connect the felt result to the sign-here table: "That's tell #2 on the sheet — the scope line that builds it is priced on slide 7." The demo earns the scope; the bridge collects it. Then stop — hand back to the deck/close.

## Roles

- **OPERATOR** — loads both devices, drives only what the buyer can't, watches the clock, cuts to fallback on any stutter, delivers the landing sentence. Never narrates over the buyer's action or the payoff silence.
- **SPONSOR** — sets the frame with their credibility ("I asked them to build this on our actual intake"), handles internal politics, is briefed on the honesty block so they can back it when the skeptic pushes.
- Split the two even if one person plays both: know which hat is on at each beat.

## Tech preflight checklist (before the room)

- [ ] Offline copy loaded on **primary AND second device**; both open with wifi OFF.
- [ ] Screen-share fallback tested (remote): can share, can hand control, audio clean.
- [ ] Live-channel: endpoint called successfully once today; embedded fallback recording plays offline.
- [ ] Zero console errors on the machine that will run it (not just yours).
- [ ] Palette/data are THIS client's (`--sf-*`, this run's DEMO_DATA) — no prior prospect's residue.
- [ ] Battery/charger, no OS update pending, notifications silenced, tab isolated.

## Misfire recovery lines (rehearse these)

| Misfire | Recovery move | Recovery line |
|---|---|---|
| Artifact won't load / crashes | Cut to second device (already open) | "I've got it on the backup — one second." (No apology spiral.) |
| Buyer's action produces a slow/odd result | Own it, use the labeled-sample framing | "That's sample data so it's illustrative — on your live volume this is where it pays off." |
| Live agent goes off-script | Trigger a recovery branch, then fallback | "Let me show you the clean run —" cut to embedded recording. |
| Skeptic objects mid-demo | Defer to the honesty block, don't argue | "Fair — and that's exactly what this does NOT claim; here's what it does." |
| Ran long / lost the room | Skip to payoff + landing sentence | Drop steps, protect the wow and the one sentence. |

The rule: **never let a misfire become a discussion.** One line, one move, keep the arc.

## The honesty block (preempt the room's skeptic)

Write, in `demo-plan.md` and hold ready aloud, what the demo deliberately does NOT claim: "This runs on sample data, not your live system — it shows the workflow, not a measured result." "This handles the common path; edge cases are phase-2 scope." Stating the boundary before the skeptic finds it converts the skeptic into a witness of your honesty. Honesty reads as competence; a demo that over-claims and gets caught loses the whole room.

## Post-demo capture → atoms (H3 Capture)

Immediately after, log to the run and mint to `FACTORY/atoms.md` (via `mint-atoms`):
- **Verbatim** — what the sponsor/room said at the payoff ("wait, it already did it?"). Quote it; the exact words are the atom.
- **Which beat landed** and which fell flat (negative signal is an atom).
- **template** atom — the run-of-show pattern / demo form if it converted (reusable for the vertical).
- **phrase** atom — the landing sentence, marked as it moved them or didn't.
- **tell-pattern** — any weakness the demo surfaced that the hunt missed.

A demo that ships without a capture plan can't teach the factory — trace, in feedback, a flat demo to the beat or form that caused it (`SKILL.md` H10), not to "be more polished."
