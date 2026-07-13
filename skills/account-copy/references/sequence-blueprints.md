# Sequence blueprints — typed meta-prompts that emit reader-specific touches

Each blueprint below is a **meta-prompt**, not a template. It defines the *structure* of a touch — purpose, subject-line grammar, body skeleton, slot map, CTA-ladder position, spacing, stop conditions — and leaves the load-bearing sentences as `{{slots}}` filled only with facts this account holds (SKILL.md H1). Reuse the skeleton across every client; make the fills unique to the reader. A blueprint that produces a piece which survives the name-swap test (SKILL.md H6) has been filled correctly.

Slot vocabulary used throughout: `{{their_tell}}` (an evidenced weakness/number from SYNTHESIS), `{{our_proof_atom}}` (1-sentence rendering of a case-atom), `{{cta}}` (one ask at the current ladder rung), `{{prior_line}}` (verbatim from PRIOR_THREAD), `{{new_tell}}` (a tell surfaced since a thread died), `{{champion}}` / `{{their_org}}` / `{{their_metric}}`.

## The CTA ladder (one rung per touch — never skip upward by two)

```
look  → a 20-second artifact: a benchmark, a finding, a 40s wedge video. Lowest commitment. Cold touch 1 starts here.
call  → 15–20 minutes. Warm start / cold touch 3+ after a look landed.
pilot → a scoped, kill-criteria'd trial. Warm-to-hot.
sign  → the dotted line. Hot only; the doc already exists ("signature is page 4").
```

Rule: a touch's `{{cta}}` sits at exactly one rung. Advance a rung only after the prior rung got a positive signal. Regression (offering `look` after a `call` stalled) is allowed and often correct.

## Subject-line grammar (2 variant patterns per touch — A/B, logged to conversion atoms)

Patterns are slot-shaped, never clever-for-its-own-sake. Forbidden: fake-Re:, false urgency, the reader's first name as bait, "quick question" (`voice-matrices.md` lexicon).
- **Observation pattern:** `{{their_tell}}` compressed to ≤6 words — e.g. `your booking page on mobile`. Cold default.
- **Proof pattern:** `{{our_proof_atom}}` outcome compressed — e.g. `cut 4-day quote lag to same-day`. Use when the tell is sensitive.
- **Advance pattern (warm/hot):** reference `{{prior_line}}` — e.g. `the pilot doc you asked about`.

---

## Arc 1 · Net-new outreach (cold → warm) — 3–5 touches

Purpose arc: earn attention on their problem → give value free → make the ask concrete → close the loop honestly.

- **Touch 1 — Hook (look).** Purpose: earn the second sentence with THEIR tell. Body skeleton (≤120 words): line 1 = `{{their_tell}}` (never our name); line 2 = why it costs them, in their metric; line 3 = one-sentence `{{our_proof_atom}}`; line 4 = `{{cta}}` = look. Subject: observation ∥ proof pattern.
- **Touch 2 — Value-add (look).** Purpose: give something useful with no ask attached to reciprocity. Body: a finding/benchmark/wedge tied to `{{their_tell}}`, ≤120 words, `{{cta}}` still a look but sharper ("worth a 15-min walkthrough?").
- **Touch 3 — Wedge (call).** Purpose: convert interest to a live demo of their own workflow step. Body references the value already given; `{{cta}}` = call.
- **Touch 4 — Proof stack (call).** Purpose: for the evidence-driven reader — a second `{{our_proof_atom}}` from the same vertical. Optional; include only if a distinct atom exists.
- **Touch 5 — Last call (look, honest).** Purpose: polite close. State a real expiry ("I'll stop here after this"), no manufactured deadline. `{{cta}}` = a low-commitment look they can act on anytime.

Send-spacing: T1 → +3 business days → T2 → +4 → T3 → +5 → T4 → +7 → T5. Compress by ~30% for hot inheritances, stretch for enterprise procurement cycles.

## Arc 2 · Post-meeting advance (warm) — 1–2 touches

- **Touch 1 — Recap + advance (next rung).** Purpose: lock the meeting's reality and move one rung. Body: bulleted decisions · owners · dates (verbatim where possible) → one-line `{{cta}}` at the next ladder rung (a call becomes a pilot). Zero re-introduction. Send within 24h.
- **Touch 2 — Nudge (same rung).** Only if T1 silent past the agreed date; references the specific commitment, not the silence.

## Arc 3 · Dormant revival — 1 touch, high bar

Purpose: re-open on a **`{{new_tell}}`** surfaced since the thread died — never on the passage of time. Body: line 1 = the new tell; line 2 = why it changes the picture; line 3 = `{{cta}}` at the rung the thread last reached (usually a look). If no `{{new_tell}}` exists, do not send (SKILL.md H9 refusal). "Just checking in" is banned.

## Arc 4 · Renewal / win-back — 1–2 touches

- **Renewal (existing account).** Body: period value delivered (dashboard-sourced, cited) → what's next → the renewal step with honest expiry (real contract date). `{{cta}}` = sign/call.
- **Win-back (churned).** Body: acknowledge specifically why they left (if known from PRIOR_THREAD) → what changed on our side, evidenced → a low-rung `{{cta}}` (look/call). No guilt, no "we miss you."

## Arc 5 · Expansion (hot, inside a live account)

Purpose: convert `{{champion}}`'s individual win into an organizational standard. Body: name the measured local win (`{{their_metric}}`, cited) → the fragmentation counter-risk (different teams solving it differently) → `{{cta}}` = a call to standardize. Templates in `voice-matrices.md` (champion-momentum).

---

## Channel adaptations

| | email | linkedin | sms (where lawful) |
|---|---|---|---|
| Length | full budget (≤120 cold / ≤160 warm) | ~50% of budget; no formatting | ≤1 sentence + `{{cta}}` |
| Subject | required (grammar above) | none (message preview is the hook — front-load `{{their_tell}}`) | none |
| Compliance surface | CAN-SPAM: identity + physical address + working opt-out on commercial sends | platform ToS; no automation that violates it | TCPA/local: prior consent for many B2C sends — verify COMPLIANCE_CTX before any SMS |
| CTA | link or reply | reply or profile-native action | reply only |
| First line | tell, never our name | tell (preview-visible) | tell, then ask — no room for warm-up |

## Stop conditions (bind every arc)

Halt the sequence immediately on any of:
- **Reply** (any) → stop automation; a human handles the thread.
- **Unsubscribe / "stop" / opt-out** → stop, add to SUPPRESSION_REF, never re-enroll.
- **Negative signal** (out-of-office naming a departure, "not the right person," bounce ×2, explicit "no") → stop; log the reason as an atom; route to disqualifier handling in `objection-protocol.md`.
- **Rung reached** → the sequence's job is done; do not keep sending past a `sign`.

Every stop is logged (who, why, which touch) so H4 dedupe and H10 conversion atoms stay accurate.
