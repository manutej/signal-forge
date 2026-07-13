# Demo specs — the buildable spec + acceptance checklist per form

This is the centerpiece: measurable artifact specifications, built to the meta-mvp bar (custom, grounded, mobile-ready, deterministic where applicable). Build to the exact spec for your chosen `DEMO_FORM`; ship nothing until its acceptance checklist passes fully. All forms share these universal rules.

## Universal rules (every form)

- **Palette via tokens only.** Color comes from `design/tokens.css` `--sf-*` custom properties. No raw hex in the artifact (re-skins per client; keeps per-client isolation). CETI chrome anchors text/grid; prospect hue leads accents/CTAs.
- **Data discipline.** Every datum is real+cited `[source · date]` or labeled "illustrative" — logged in `04-demo/DEMO_DATA.md`. Never invented-as-theirs. (`../../forge/references/evidence-rules.md`.)
- **Offline, self-contained.** Single `.html` (or a folder ≤2MB) that opens from disk with no network; all fonts/assets/JS embedded.
- **Mobile-ready.** Legible and operable at 380px width (sponsors forward links to phones).
- **Zero console errors.** Open devtools; a clean console is a pass gate, not a nicety.
- **Seconds-to-payoff ≤40s.** From the buyer's first action to the "wow" beat. Instrument it: state the target in `demo-plan.md` and measure it in rehearsal.

---

## (i) Interactive workflow enactment

The buyer performs their own step; the improvement happens live. This is the default and the highest-converting form.

**State machine (define explicitly before coding).** Enumerate:
- **States** — every screen/mode (e.g. `empty → input → processing → result → compare`). No dead states, no unreachable states.
- **Transitions** — the event that moves each state to the next, and the guard (what must be true).
- **The buyer's action at each state** — exactly what they click/type/say. Every non-terminal state has a buyer action or an auto-advance with a visible reason. If a state has no buyer action and no auto-advance, it's dead — cut it.
Expose the machine in `demo-plan.md` as a table: `state | buyer action | transition event | next state`.

**Before/after framing (mandatory).** Their *current* step must be visible (the slow form, the manual quote, the blank report) before the improved step runs live. The contrast IS the argument. Two patterns: side-by-side (current | improved) or sequential (show today's pain, then "now watch"). The buyer must be able to name what changed in one sentence.

**Data labeling.** Prefill fields with the buyer's real public data where cited, or clearly-marked sample ("Sample record — illustrative"). A visible legend states which is which. Never present sample throughput/accuracy as their measured result.

**Perf budget.** ≤2MB total; loads offline; first meaningful paint <1s on a laptop; interaction latency <100ms (no spinners on the buyer's own action unless the spinner IS the point and resolves <2s). 380px mobile clean.

**Instrumented "wow" moment.** Identify the single beat where the payoff lands (the instant answer, the assembled quote) and where in the state machine it occurs. Target seconds-to-payoff ≤40s from first action; record the measured value from rehearsal in `demo-plan.md`.

**Acceptance checklist — workflow enactment (all must pass):**
- [ ] State machine documented; no dead/unreachable states; every non-terminal state has a buyer action or reasoned auto-advance.
- [ ] Buyer performs ≥1 real action (not a scripted click-through).
- [ ] Before/after contrast is visible; buyer can name the change in one sentence.
- [ ] All data labeled real-cited or "illustrative"; legend present; nothing invented-as-theirs.
- [ ] ≤2MB, single file, offline, zero console errors, clean at 380px.
- [ ] Seconds-to-payoff measured ≤40s; wow beat identified in `demo-plan.md`.
- [ ] Palette via `--sf-*` only; passes design-rigor QA ladder.

---

## (ii) Animated explainer

When the mechanism must be SEEN. Built on the **ceti-episode** format — do not reinvent it; use the `ceti-explainer` skill (with `motion-media-l2`), or hand-build to its contract.

**Contract (binding):**
- **8 beats**, total ~35–45s (~40s default). Beat 1 introduces the persistent anchor; beat 8 is titled "Why it matters" and lands the aha.
- **One deterministic clock.** The episode is a pure function of time `t`; `render(t)` reconstructs any frame. No `setTimeout`/scroll/hover driving state. This is what makes scrub, replay, and reduced-motion correct for free.
- **One moving SVG diagram**, anchor + cross-faded working scenes (one visible at a time, via `ex.seg`) + a detail band. Build nodes once, mutate in render (no create/destroy in render).
- **Real numbers**, derived in code and asserted (`__AUDIT`), cited or labeled — the detail band shows the worked figure/payload/trace, never a hand-typed derived value.
- **Player chrome:** scrub, captions (one plain sentence per beat), chapters, keyboard; palette via role tokens (map `--ex-*` to the client's `--sf-*`), so it's their brand.
- **Self-contained `.html`**, offline. Run the ceti gate (`node assets/gate.mjs`) — every assertion PASS — plus mid-beat snapshots for overlaps.

**Acceptance checklist — animated explainer (all must pass):**
- [ ] Exactly 8 beats; total 35–45s; beat 8 = "Why it matters" and lands the aha.
- [ ] Deterministic: any scrubbed/paused frame is clean (no two same-region scenes half-lit); ceti gate PASS.
- [ ] Every on-screen number derived in code + cited or labeled "illustrative"; `__AUDIT` passes.
- [ ] Scrub + captions + chapters + keyboard all work; reduced-motion end-state is legible.
- [ ] Palette via role tokens mapped to `--sf-*`; single offline file; zero console errors; 380px clean.

---

## (iii) Live-channel demo

When the offer is a conversation (phone/chat/voice). The buyer talks to it.

**Script grammar (define all four):**
- **Opening** — the agent's first turn: who it is, in the client's voice, ≤2 sentences. Sets the frame the buyer plays into.
- **Buyer action** — the exact prompt you invite ("ask it to book a Tuesday appointment", "tell it your policy number"). Scripted enough to hit the wow, open enough to feel real.
- **Agent behavior contract** — what the agent will reliably do on that input: the intent it catches, the data it returns, the tone it holds. State the boundary of competence explicitly.
- **Recovery branches** — for each likely off-script input or failure (misheard, out-of-scope ask, silence, API error): the agent's graceful line and how the operator steers back. No dead air, no raw error surfaced to the room.

**Staging artifact requirements:** a callable number or clickable chat endpoint reachable in the meeting; a second device provisioned (phone reception fails); the client palette on any visible chat UI (`--sf-*`).

**Embedded fallback recording (ALWAYS).** A pre-recorded clean run of the ideal exchange, embedded in the demo page and playable offline. If the live path stutters or the network drops, you cut to the recording without leaving the artifact. For async-link delivery, the recording IS the primary path. Shipping a live-channel demo without an embedded fallback is a refusal condition.

**Acceptance checklist — live-channel (all must pass):**
- [ ] Opening, buyer action, agent behavior contract, and ≥2 recovery branches all scripted in `demo-plan.md`.
- [ ] Live endpoint reachable; second device provisioned; chat UI (if any) uses `--sf-*`.
- [ ] Embedded fallback recording plays offline from the demo page.
- [ ] Any data the agent cites is real-cited or labeled "illustrative"; no invented client facts.
- [ ] Recovery lines rehearsed; operator can cut to fallback in <5s; run-of-show executed (`run-of-show.md`).

---

## Reusable scaffolds

Once a form's state machine/shell/episode works for a vertical, bank it as a **template** atom in `FACTORY/atoms.md`. The next prospect in that vertical forks the scaffold and re-skins (new `--sf-*`, new DEMO_DATA, new wedge) rather than rebuilding — this is how the harness runs demos at scale without regressing quality.
