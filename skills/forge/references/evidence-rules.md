# Evidence rules — citations, unknowns, and automated triage

Binding across every skill in this plugin. These rules outrank speed, polish, and persuasion: a beautiful deck with one invented number is a losing deck.

## 1. Every number is sourced or flagged

- Every client-facing number, benchmark, or claim carries a source tag and date: `[source-name · yyyy-mm-dd]` with a link in CITATIONS.md.
- Estimates are visibly flagged `EST` with the basis of estimation stated ("EST — midpoint of two industry surveys [a][b]").
- Never present "plausible vendor stats" as facts. This is the historically most common failure class (first Stage-3b audit: 5 adjusted + 1 unverifiable of 37 claims, all in this class).
- Entity identifications from research (which company, which owner, which footprint) stay flagged UNCONFIRMED until a human verifies.

## 2. Evidence-or-unknown: never invent

If a fact cannot be established from research and cannot be honestly inferred (with the inference labeled as such), it does NOT appear in any artifact. It goes to the unknowns ledger:

`01-research/UNKNOWNS.md` — one row per item:

| Unknown | Why it matters | Triage route | Status |
|---|---|---|---|

## 3. The auto-triage ladder

Before any unknown reaches a human, attempt to resolve it automatically, in this order, logging what was tried:

1. **The prospect's own materials** — website, pricing pages, careers pages, published case studies, filings, app-store listings, review profiles.
2. **Targeted web search** — news, directories, licensing databases, platform registries.
3. **Public statistics** — government data (BLS, Census, agency datasets), industry association reports, published benchmarks. Date everything; regulatory and market facts decay fast.
4. **Labeled inference** — when 1–3 bound the answer, state the inference and its basis explicitly ("their team page lists 6 techs; fleets that size typically… [source]"). An inference is never laundered into a fact.
5. **Residual → human** — only what survives 1–4 becomes a discovery question, written so the sponsor can answer it in one sentence on a call.

## 4. NEEDS.md — the standing "what else do we need" artifact

Every run maintains `01-research/NEEDS.md`: the list of additional information that would materially improve the bid, each item tagged with its triage route (auto-resolvable vs. requires-human vs. requires-prospect). Re-run the ladder against this file before every client-facing shipment; items resolved by public sources get promoted into SYNTHESIS with citations.

## 5. Stage-3b — independent adversarial citation audit

Before ANY artifact ships client-facing:

- Spawn a fresh agent (never the researcher) with the artifact set + CITATIONS.md.
- It re-verifies every load-bearing claim against linked sources and returns verdicts: VERIFIED / CORROBORATED / ADJUSTED / UNVERIFIED.
- ADJUSTED and UNVERIFIED items are corrected in EVERY artifact (regenerate, never hand-patch), and the audit is written to `01-research/CITATIONS.md` with a dated audit block.
- A shipment without a Stage-3b block is not DONE.

## 6. One-directional flow

Research → SYNTHESIS → artifacts. Artifacts ingest only SYNTHESIS-vetted numbers. A number appearing in two artifacts must exist once in SYNTHESIS — never copied artifact-to-artifact, never introduced inside an artifact.
