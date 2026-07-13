# Form decision tree — choose the demo form from the tell + buyer context

The form is chosen, never defaulted. The wrong form makes the strongest wedge land flat. Resolve `DEMO_FORM` here before writing any code, using the tell (what weakness the demo attacks) and `MEETING_CONTEXT` (in-room | remote | async-link; sponsor depth technical | mixed | non-technical). Feed the outcome to `demo-specs.md`.

## The four forms

- **workflow-enactment** (default) — a single-file interactive HTML artifact where the buyer performs their own step with the improvement live.
- **animated-explainer** — a ceti-method episode (8 beats, ~40s) that makes an invisible mechanism visible.
- **live-channel** — a callable/clickable conversational agent (phone/chat) the buyer talks to, with an embedded fallback recording.
- **hybrid** — an explainer that hands off into an enactment (or an enactment with a 20s explainer cold-open). Use only when one form genuinely can't carry the wedge alone; never as indecision.

## Decision nodes (walk in order; first decisive answer wins)

**Node 1 — Is the buyer's step interactive, and can the buyer DO it in the room/on the link?**
- YES → candidate: **workflow-enactment**. The buyer touching their own step is the highest-conversion form; prefer it whenever the step is a discrete action (submit, quote, classify, assemble, search). Go to Node 3.
- NO (the value is a process the buyer watches unfold, not an action they take) → Node 2.

**Node 2 — Is the mechanism VISIBLE (a flow/pipeline/transformation you can draw) or EXPERIENTIAL (something you converse with)?**
- VISIBLE and the point is *"here is how the machine works"* (an agent pipeline, a data flow, a scoring model, a routing decision) → **animated-explainer**. Motion teaches what a static diagram can't.
- EXPERIENTIAL and the offer IS a conversation (a phone receptionist, a chat triage agent, a voice intake) → **live-channel**. The buyer must hear/feel the turn-taking; an explainer of a conversation is a pale substitute.

**Node 3 — In-room vs remote vs async-link?**
- **in-room** → any form works; workflow-enactment shines (hand them the laptop/phone). Preflight for no-wifi (offline single file). Live-channel needs a second device + embedded fallback (cell reception fails).
- **remote (screen-share)** → workflow-enactment and animated-explainer are safest (you drive, or send the link). Live-channel over screen-share is risky (audio lag) — prefer async-link or embed the recording as primary.
- **async-link (sponsor forwards to committee)** → must be self-contained and self-explanatory: workflow-enactment with an inline setup line, or animated-explainer (self-playing). Live-channel async = the fallback recording IS the demo; make it the primary path.

**Node 4 — Sponsor technical depth (tie-breaker / framing).**
- **technical** → they'll want to see the mechanism and poke edges; workflow-enactment with visible state, or animated-explainer with the real payload in the detail band.
- **non-technical** → hide the machine, show the outcome; workflow-enactment with a single obvious action, or a lay-audience explainer. Never open a non-technical room with a pipeline diagram.
- **mixed** → lead with the outcome (enactment), keep the mechanism one click away for the technical skeptic.

## Per-leaf rationale + anti-patterns (when this form FLOPS)

| Leaf | Why it wins here | Flops when (anti-pattern) |
|---|---|---|
| **workflow-enactment** | Buyer feels the improvement in their own hands; muscle memory beats slides. | The step isn't really theirs (generic vertical form) → demonstrates nothing. Too many controls → they fumble, payoff buried past 40s. Requires live data you don't have → fabrication risk; use labeled sample instead or switch form. |
| **animated-explainer** | Makes an invisible flow followable; great for "how does your agent actually work?" | Used when the buyer could just DO the step → you replaced a touch with a watch (weaker). Used for a conversation → a diagram of talking is lifeless; go live-channel. Overlong/overloaded → violates the 8-beat, ~40s contract. |
| **live-channel** | Buyer converses with the offer; nothing sells a phone agent like calling it. | Shipped without an embedded fallback → one dropped call kills the room. Over screen-share with lag. Non-deterministic agent that can go off-script with no recovery branch → refuse until the script grammar + recovery are defined (`demo-specs.md`). |
| **hybrid** | One wedge needs both context (explain) and proof (enact). | Chosen out of indecision → doubles build cost and dilutes the one payoff. If either half could carry the wedge alone, drop to that single form. |

## Output of this step

Record in `demo-plan.md`: the chosen `DEMO_FORM`, the node path that selected it, and the one anti-pattern you are actively avoiding. If `MEETING_CONTEXT` is UNKNOWN, treat as async-link (most constrained) and note the assumption. Then build to that form's section in `demo-specs.md`.
