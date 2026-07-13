# signal-forge

A deliverable-factory system for turning a single prospect signal (an email, a call note, a lead) into a complete, evidence-grounded sales package — and for minting new reusable factories for recurring deliverable categories.

## Skills

| Skill | Purpose |
|---|---|
| `run-factory` | The flagship orchestration harness — runs a factory end-to-end on one prospect signal or a batch: intake → digest → research → weakness hunt → synthesis → citation audit → fan out artifacts. |
| `hunt` | Hunts a prospect's provable weaknesses and buying tells from public sources into a typed, cited tells-dossier. |
| `design-dna` | Extracts a prospect's real brand palette and harmonizes it into a WCAG-audited token set so deliverables feel already theirs. |
| `bid-contract` | Emits deal-specific bid paperwork — proposal, contract skeleton, pricing-floor math — from a typed clause system. |
| `demo-forge` | Builds a touchable sample (interactive prototype, animated explainer, or live-channel demo) that enacts the buyer's own workflow. |
| `pitch-deck` | Builds the proposal slide deck — animated single-file HTML by default, .pptx when needed — walking from tells to sign-here. |
| `workshop-kit` | Produces a complete lab-first workshop/training deliverable set for a client engagement. |
| `account-copy` | Emits reader-specific outreach, follow-ups, one-pagers, case studies, and renewal notes. |
| `forge` | Forges (or edits) a new reusable deliverable FACTORY — the meta-meta skill that mints the machines that produce client artifacts. |
| `mint-atoms` | The compounding engine — captures reusable knowledge atoms from every run and correction, with append-only ledgers and a refresh cadence. |

## Install

Unzip and place the `signal-forge` directory wherever your Claude Code / Cowork plugin directory expects it, or install directly from the `.plugin` file via the Cowork UI.

## Structure

```
signal-forge/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── run-factory/
│   ├── hunt/
│   ├── design-dna/
│   ├── bid-contract/
│   ├── demo-forge/
│   ├── pitch-deck/
│   ├── workshop-kit/
│   ├── account-copy/
│   ├── forge/
│   └── mint-atoms/
└── README.md
```

Each skill folder contains a `SKILL.md` (frontmatter + instructions) and a `references/` directory with detailed supporting material loaded on demand.
