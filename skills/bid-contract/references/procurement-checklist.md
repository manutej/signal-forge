# Procurement checklist — surviving the buyer's gauntlet at scale

A won bid still dies in procurement. Procurement is a critical-path gate
(`../../forge/references/factory-schema.md`, rule 4): the timeline keys to it, and its costs enter the
floor (`floor-math-worksheet.md`, gate-clearing line). This file is how a small firm survives
enterprise procurement repeatedly and fast, and how procurement terms feed back into pricing and
clause selection.

## The standard gauntlet

Expect some subset of these, scaled by `BUYER_PROCUREMENT_MATURITY` (a typed intake slot:
`{low|medium|high|UNKNOWN}`). High-maturity buyers run all of it; low-maturity buyers may run almost
none — but confirm rather than assume.

| Item | What they ask | Honest small-firm posture |
|---|---|---|
| **Security questionnaire** | A standardized questionnaire on your controls | Answer truthfully. Where a control is partial, say "in progress, target date" — never claim a control you don't have. A precise "not yet, here's our compensating control" beats a false "yes." |
| **Vendor onboarding** | Registration in their vendor system, banking/tax details | Pre-stage the standard fields; respond same-day. This is throughput, not risk. |
| **Insurance / W-9 / COI** | Certificate of insurance at stated limits, tax form | Keep a current W-9 and a COI you can raise to common limits quickly. Know your carrier's turnaround — it is a real gate cost and a timeline line. |
| **Data-processing addendum (DPA)** | A processing agreement under their data-law regime | Bind to `clause-library.md` fam. 7. If `DATA_LAW_REGIME` is UNKNOWN, flag it — never sign a regime-specific DPA blind. |
| **SOC 2 / audit question** | "Are you SOC 2 certified?" | Honest posture for a small firm: state what you *do* have (named controls, subprocessor list, security practices) and your roadmap. Do not fake a report. Offer a security-controls summary as the compensating artifact. Many buyers accept this for a pilot. |

## Response-time SLAs for procurement requests

Speed through procurement is a competitive advantage a small firm actually has. Target internal SLAs:
- Vendor-onboarding forms: **same business day.**
- Security questionnaire: **within 3 business days** (faster if the pre-staged answer bank covers it).
- COI / W-9 / standard docs: **same day** from the pre-staged pack.
- Redline turnaround on their paper: **within 3 business days**, flagging any red-line clause
  (below) immediately rather than at the end.

Slow procurement response signals a vendor who will be slow in delivery. Fast, precise responses are
themselves a trust signal.

## Pre-staged document pack (keep current, per firm — reused across all clients)

This is shared machinery (H4): stage once, reuse every deal. Keep a maintained pack:
- Current **W-9** (or local tax equivalent) and banking/remittance details.
- **COI** template and the carrier contact for raising limits.
- A **security-controls summary** (one page: what controls exist, subprocessor list, data-handling
  practices, incident process) — the compensating artifact for the SOC 2 question.
- A **standard subprocessor list**, dated.
- A **master clause set** — the firm's preferred position for each `clause-library.md` family, so
  redlining their paper is selecting from known positions, not drafting from scratch.
- A **security-questionnaire answer bank** — canned, truthful answers to the common questions, updated
  as controls mature.

Per client, isolate only the deal-specific values (entity, DPA regime, limits requested) — the pack
itself never changes per client.

## Red flags that reprice or kill the deal

Surface these the moment they appear in the buyer's paper — they change the floor, the pricing shape,
or whether to proceed at all:

- **Unlimited liability / uncapped indemnity.** Hard red line (`clause-library.md` fam. 11). Either
  cap it or reprice dramatically for the retained risk; usually a walk-away for a small firm.
- **IP assignment overreach.** A demand to assign background/general-purpose IP or the framework — not
  just the deliverable. Refuse (fam. 8); it gives away the factory that serves every other client.
- **Net-90+ payment terms.** Finances the client at our risk. Either shorten (fam. 6), add a deposit,
  or price the working-capital cost into the floor. Net-90 with no deposit and no late remedy is a
  reprice-or-decline trigger.
- **Outcome guarantees pre-proof.** Procurement sometimes inserts "vendor guarantees N units/results."
  Refuse (H9); the pilot carries calibration, not a guarantee.
- **Absolute security warranties.** "Vendor warrants the data will never be breached." No firm can
  sign an absolute; offer "commercially reasonable safeguards" (fam. 7) instead.
- **Unilateral termination for convenience with no payment for delivered work.** Refuse (fam. 10);
  delivered-and-accepted work is always paid.
- **Most-favored-nation / exclusivity smuggled into standard terms.** A market restraint hiding as a
  non-solicit — reprice as a paid exclusivity or strike it (fam. 12).

## How procurement feeds back into the bid

- Gate-clearing costs (questionnaire prep, COI, DPA legal review) enter the **floor** — a
  high-maturity buyer costs more to onboard, so the floor rises and prices with it.
- Procurement maturity informs the **pricing shape**: a high-maturity buyer with slow net terms biases
  away from thin-margin performance-max toward a retainer or pilot with a deposit.
- Red-flag clauses trigger **regeneration**, not hand-patching: change the input slot (e.g., a
  negotiated liability cap) and regenerate the contract from the clause library.
- Unknown procurement requirements go to `NEEDS.md`/TBDs — never assume a buyer has no gauntlet.
