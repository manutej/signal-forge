# Use-case taxonomy — the families a forge serves

The map of recurring sales, copywriting, and account-material categories. Each family gives the forger a **nearest neighbor to extend from** (the Kan-extension step of `forging-protocol.md` §2) and the **typical deltas** to expect from the universal slot set in `factory-schema.md`. These are starting points, not fixed factories — always re-derive and re-test against the actual `VARIANTS_TO_COVER`. Example-agnostic throughout: families are classes, never instances.

Read each row as: **signal type · win condition · slot deltas from universal · typical gates · artifact contract · nearest seed.** The universal slots (RAW_SIGNAL, CORE_DOMAIN, DELIVERY_DOMAIN, PROOF_CONTEXT, TARGET_CONTEXT, RELATIONSHIP_WARMTH, BUDGET_SIGNAL, INCUMBENT, CHANGE_APPETITE, DEADLINE_SIGNAL, AMBIGUITIES) are assumed present in every family; only the deltas are listed.

## 1. New-business bid (the seed family)
- **Signal:** an inbound or sourced prospect note describing a business that might buy.
- **Win:** `win` — land net-new work.
- **Slot deltas:** none beyond universal; this family defines the universal set.
- **Gates:** licensing, platform verification, compliance registration, security/vendor review, procurement.
- **Artifacts:** intake-digest, research + synthesis, dashboard, bid (3 pricing shapes), demo plan, optionally deck.
- **Nearest seed:** `factory-bid-package-v0.3.md` (the canonical seed for the whole plugin).

## 2. Expansion / QBR (account growth)
- **Signal:** an existing account reaches a review cadence or shows an expansion opening.
- **Win:** `expand` — grow an account already served.
- **Slot deltas:** ADD `RELATIONSHIP_HISTORY: str` (# mislabeling-cost: read the account's trust level wrong and the ask over- or under-reaches); ADD `CURRENT_SCOPE: str` (what we already deliver — expansion must not re-sell it); RETIRE `INCUMBENT` (we are the incumbent — replace with `EXPANSION_FRONTIER: str`).
- **Gates:** internal budget cycle, sponsor renewal authority, results-to-date verification.
- **Artifacts:** QBR narrative (results vs. promises, sourced), expansion proposal, roadmap; bijection = delivered-wins ↔ next-scope ↔ incremental-price.
- **Nearest seed:** bid seed, with the tells lane repointed from external weakness to unrealized-value-in-account.

## 3. Launch copy (go-to-market copywriting)
- **Signal:** a product/feature launch is scheduled.
- **Win:** `win` (attention/conversion), sometimes `enable`.
- **Slot deltas:** ADD `LAUNCH_ARTIFACT_SET: list` (landing page, email sequence, social, PR); ADD `CHANNEL_CONSTRAINTS: list[str]` (# mislabeling-cost: wrong channel rules → non-compliant or off-format copy); ADD `VOICE_REFERENCE: str|UNKNOWN` (brand voice source).
- **Gates:** legal/claims review, channel policy (ad platform rules), brand approval.
- **Artifacts:** message architecture, per-channel copy, claim-source map; bijection = audience-pain ↔ message ↔ proof-point (every claim sourced or legal-reviewed).
- **Nearest seed:** account-copy patterns; research lanes collapse to audience + competitive-claims.

## 4. Onboarding kit (post-sale enablement)
- **Signal:** a deal closes; the client must be activated.
- **Win:** `enable` — reduce time-to-value, prevent early churn.
- **Slot deltas:** ADD `USER_ROLES: list[str]` (# mislabeling-cost: wrong role map → material aimed at the wrong reader); ADD `SUCCESS_MILESTONE: str` (the first-value moment); RETIRE pricing-related slots.
- **Gates:** access provisioning, data migration approval, security onboarding.
- **Artifacts:** activation checklist, role-based guides, first-value walkthrough; DONE substitutes a competence/acceptance gate for pricing.
- **Nearest seed:** workshop-kit patterns for the lab-first structure.

## 5. Workshop / training program (competence delivery)
- **Signal:** a client wants a team upskilled on the client's own stack.
- **Win:** `enable`.
- **Slot deltas:** ADD `AUDIENCE_LEVEL: {novice|mixed|advanced}` (# mislabeling-cost: wrong level → labs too easy or unrunnable); ADD `CLIENT_STACK: str` (exercises must run on it); ADD `SESSION_FORMAT: {in-person|remote|hybrid}`.
- **Gates:** environment/access for labs, facilitator scheduling, IP/recording policy.
- **Artifacts:** lab-first agenda, exercises on the client's stack, facilitator guide, handouts, follow-up plan; bijection = skill-gap ↔ lab ↔ measurable competence gain.
- **Nearest seed:** the `workshop-kit` skill's structure.

## 6. Renewal / win-back (retention)
- **Signal:** a renewal date approaches, or a lapsed account shows re-entry potential.
- **Win:** `retain`.
- **Slot deltas:** ADD `CHURN_SIGNAL: str|UNKNOWN` (# mislabeling-cost: misread the churn reason → address the wrong objection); ADD `VALUE_DELIVERED: str` (evidence of results, sourced); ADD `RENEWAL_STANCE: {defend|reprice|re-scope}`.
- **Gates:** results verification, budget re-approval, competitive-displacement risk check.
- **Artifacts:** value-recap (sourced), renewal proposal, risk-and-remedy note; bijection = at-risk-value ↔ remedy ↔ renewal-terms.
- **Nearest seed:** expansion/QBR family, tells lane repointed to churn drivers.

## 7. Partnership / alliance pitch
- **Signal:** a potential partner or channel relationship surfaces.
- **Win:** `win` (mutual), a two-sided variant.
- **Slot deltas:** ADD `PARTNER_ASSETS: str` (what they bring); ADD `MUTUAL_VALUE: str` (# mislabeling-cost: a one-sided read kills a partnership pitch); ADD `GOVERNANCE_MODEL: str|UNKNOWN`.
- **Gates:** legal/partnership agreement, revenue-share/IP terms, exec sponsorship both sides.
- **Artifacts:** joint-value thesis, partnership model, mutual roadmap; bijection becomes two-sided: each party's gap ↔ shared scope ↔ value split.
- **Nearest seed:** bid seed with a duplicated buyer's-world lane (one per party).

## 8. Audit / assessment report (diagnostic deliverable)
- **Signal:** a client requests an evaluation of a current state.
- **Win:** `win` (often the wedge into a larger engagement) or `enable`.
- **Slot deltas:** ADD `ASSESSMENT_SCOPE: str` (what is being audited); ADD `MATURITY_BASELINE: str|UNKNOWN`; ADD `REMEDIATION_APPETITE: {advise|co-execute|hand-off}`.
- **Gates:** data-access approval, confidentiality/NDA, findings-review sign-off.
- **Artifacts:** findings dossier (every finding sourced/dated), maturity scorecard, remediation roadmap; bijection = finding ↔ recommendation ↔ (optional) engagement scope.
- **Nearest seed:** research + synthesis stages of the bid seed, artifact contract repointed from persuasion to diagnosis.

## Using the taxonomy

1. Match `USE_CASE_NAME` to the nearest family; if none fits, pick the closest and mark the mismatch as `NEW`/`UNTESTED` in the part-transfer table. 2. Pull that family's `Nearest seed` as `NEAREST_FACTORY`. 3. Treat the slot deltas as *candidates* — apply the §3 add/rename/retire rules against the real `VARIANTS_TO_COVER`, not this list. 4. When a forge run discovers a delta or gate this taxonomy lacks, mint it as a `factory-pattern` atom and, if it recurs across a family, add a row here rather than hand-patching individual factories (SKILL.md H10). The taxonomy is itself under the `Improve` endofunctor — it grows as the practice does.
