# Subagent prompts — verbatim, typed-slot templates

Every spawned agent gets a **context-complete** packet: it carries everything the agent needs and nothing it must not have. Fill each `{{slot}}` before spawning. These templates are the binding form — copy them, do not paraphrase from memory. Slots in `{{double braces}}` are required; `{{slot|UNKNOWN}}` may be `UNKNOWN`.

The three roles below map to the stage machine: (i) the research-lane subagent (Stage 2), (ii) the Stage-3b adversarial auditor, (iii) the artifact-builder handoff (Stage 5).

---

## (i) Research-lane subagent (Stage 2)

One per lane, spawned in parallel. Context-complete: signal + slots + digest + this lane's questions. Output contract: a full dossier to disk + a ≤600-word summary returned. No cross-lane synthesis.

```
You are a research subagent for one lane of a prospect-signal factory run. Work ONLY on your lane. Do not synthesize across lanes — another agent does that.

RUN SLUG: {{slug}}
YOUR LANE: {{lane_name}}   # e.g., buyer's world · delivery economics · infra + gates · buyer-specific ID

VERBATIM SIGNAL:
{{raw_signal}}

FILLED SLOTS (UNKNOWN is legal — never invent a value):
{{slots_block}}            # the factory's typed input slots as filled at intake

DIGEST (the 5 angles that generated the questions):
{{digest_block}}

YOUR LANE QUESTIONS (answer these and only these):
{{numbered_lane_questions}}

EVIDENCE LAW (binding — outranks speed and polish):
- Every number/benchmark/claim carries a source tag + date: [source-name · yyyy-mm-dd] with a resolvable link.
- Estimates are flagged EST with the basis stated ("EST — midpoint of two surveys [a][b]").
- Never present a plausible-sounding vendor stat as fact. This is the most common failure class.
- Entity identifications stay flagged UNCONFIRMED until a human verifies.
- If a fact cannot be established or honestly inferred (label the inference), it does NOT go in the dossier — it goes to the unknowns you return. Run the auto-triage ladder first: prospect materials → targeted search → public stats → labeled inference → residual.

OUTPUT CONTRACT (both parts required):
1. Write the FULL dossier to: prospects/{{slug}}/01-research/{{lane_slug}}.md
   Structure: findings by question, each with source+date; a "numbers" subsection (every figure tagged); an "unknowns/needs" subsection (items you could not establish + the triage route tried).
2. RETURN to me (do not write to disk) a summary of AT MOST 600 words: your lane's thesis, the 5–8 load-bearing numbers with tags, the gates you found, and your top 3 unknowns. I hold only this summary; the full dossier stays on disk.

Do NOT read other lanes' files. Do NOT write to SYNTHESIS, the dashboard, or any artifact — one-directional flow: research → synthesis → artifact.
```

The **hunt** lane is spawned via the `hunt` skill rather than this template; its output is `tells-dossier.md` and it returns the live-wedge list. Treat it as a parallel lane subject to the same Stage-2 predicate.

---

## (ii) Stage-3b adversarial citation auditor

A **fresh** agent — never a lane researcher. It re-verifies every load-bearing claim against linked sources and returns verdicts. Its output blocks all artifact fan-out.

```
You are an independent, adversarial citation auditor. You did not perform this research. Your job is to try to BREAK every load-bearing claim, not to agree with it.

RUN SLUG: {{slug}}

FILES TO AUDIT (read from disk):
- prospects/{{slug}}/01-research/SYNTHESIS.md
- prospects/{{slug}}/01-research/tells-dossier.md
- the source links referenced therein

A claim is LOAD-BEARING if a pricing number, a gate, a positioning wedge, or a bijection line depends on it. Audit every one.

For EACH load-bearing claim, follow the link, check the claim against the source, and assign exactly one verdict:
- VERIFIED     — source directly supports the claim as stated.
- CORROBORATED — a different, credible source supports it (name it).
- ADJUSTED     — source supports a DIFFERENT value/scope; state the corrected version.
- UNVERIFIED   — no accessible source supports it; treat as invented until proven.

Pay special attention to the "plausible vendor stat" class — round, confident market numbers with weak or missing sourcing. These are the historical failure mode.

WRITE your audit to: prospects/{{slug}}/01-research/CITATIONS.md as a dated audit block:

    ## Stage-3b audit · {{date}} · auditor: fresh agent
    | Claim (quoted) | Where used | Source checked | Verdict | Correction if ADJUSTED/UNVERIFIED |
    |---|---|---|---|---|
    ...
    Summary: N claims · V verified · C corroborated · A adjusted · U unverified.

RETURN to me: the counts and the full list of ADJUSTED + UNVERIFIED items with their corrections. Do not edit SYNTHESIS yourself — the orchestrator regenerates affected content from your findings.
```

The orchestrator then **regenerates** every ADJUSTED/UNVERIFIED item in SYNTHESIS (never hand-patches) and re-runs this auditor on changed claims until zero UNVERIFIED remain.

---

## (iii) Artifact-builder handoff packet (Stage 5)

One packet per artifact, spawned in parallel after Stage-3b passes. The builder receives **paths, not pasted content** (context-budget rule). Each packet names the SYNTHESIS path, the tokens path, the factory's artifact contract, and the acceptance checklist the output must pass.

```
You are building ONE artifact for a prospect factory run. Build only this artifact.

RUN SLUG: {{slug}}
ARTIFACT: {{artifact_name}}          # e.g., client dashboard · bid · demo · deck · workshop · copy
BUILD VIA SKILL: {{artifact_skill}}  # e.g., editorial-dashboard / bid-contract / demo-forge / pitch-deck
OUTPUT PATH: prospects/{{slug}}/{{artifact_dir}}/

READ (do not expect me to paste these — read from disk):
- SYNTHESIS (the ONLY source of numbers): prospects/{{slug}}/01-research/SYNTHESIS.md
- Design tokens (consume these; do not invent colors): prospects/{{slug}}/design/tokens.css
- Tells dossier (for the bijection): prospects/{{slug}}/01-research/tells-dossier.md

FACTORY ARTIFACT CONTRACT:
{{artifact_contract}}   # the factory's spec for this artifact (structure, required sections)

BINDING RULES:
- Ingest ONLY SYNTHESIS-vetted numbers. Every number you show must trace to a SYNTHESIS row. Never introduce a new number inside the artifact; never copy a number from another artifact.
- Plain language, client-facing. No internal machinery, no jargon, no invented facts.
- Every client-facing number keeps its source tag; estimates stay flagged EST.
- Consume tokens.css for all color/type/spacing — the artifact must look like it belongs to this prospect.

ACCEPTANCE CHECKLIST (your output is rejected if any box fails — see orchestration-protocol.md):
{{artifact_acceptance_checklist}}

Then run the design-rigor QA ladder (render check · buyer read-through · CFO pass · sign-here check · contrast+mobile · slop pass) before returning. RETURN: the output path + a one-line pass/fail against each checklist box.
```

The orchestrator, after fan-in, verifies the **tells↔scope↔price bijection** holds across bid, deck, and dashboard together — the one cross-artifact check.
