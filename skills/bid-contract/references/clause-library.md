# Clause library — the typed clause system

The contract is not a document; it is an **assembly of typed clauses**. Each family below is a
reusable unit shared across every client. A run selects the families it needs, binds each `{{slot}}`
to a deal-specific value drawn from SYNTHESIS or an intake slot, and emits plain-language paper. The
library is the shared machinery (H4); the bound values are the only thing that varies per run.

**Discipline that applies to every clause.**
- Every clause ships with the caveat that final legal terms require the client's own attorney. This
  library produces a *negotiation-ready draft*, not executed legal advice.
- Numbers inside a clause obey `../../forge/references/evidence-rules.md`: sourced-or-flagged, and any
  entity name stays `UNCONFIRMED` until a human verifies it.
- Slots left `UNKNOWN` never silently default. They render as a bracketed `[[TBD: one-sentence
  question]]` so the reader sees the hole. This is especially strict for jurisdiction-dependent terms
  (governing law, liability caps, data law) — see the omit/flag rule per clause.
- "Negotiation range" is stated as **principles, never numbers**. Numbers come from the floor
  (`floor-math-worksheet.md`) and pricing model (`pricing-shapes.md`) at run time. A red line is a
  term we never concede regardless of deal size.

Slot type grammar: `NAME: type = legal-safe-default` (a default is what the clause renders when the
slot is present but the deal is silent; `UNKNOWN` inputs still surface as TBD, never the default).

---

## 1. Parties + entity verification

- **Purpose.** Name who is bound. The single most common cheap error is contracting with the wrong
  legal entity (a d/b/a, a holding co, a dissolved LLC).
- **Slots.** `PROVIDER_LEGAL_NAME: str` · `PROVIDER_ENTITY_TYPE: str` ·
  `CLIENT_LEGAL_NAME: str|UNCONFIRMED` · `CLIENT_ENTITY_TYPE: str|UNCONFIRMED` ·
  `CLIENT_JURISDICTION_OF_FORMATION: str|UNKNOWN` · `SIGNATORY_TITLE: str = "authorized signatory"`.
- **Pattern.** "This Agreement is between {{PROVIDER_LEGAL_NAME}}, a {{PROVIDER_ENTITY_TYPE}}
  ('Provider'), and {{CLIENT_LEGAL_NAME}} [[UNCONFIRMED — verify exact registered name and entity
  type before signature]], a {{CLIENT_ENTITY_TYPE}} organized under the laws of
  {{CLIENT_JURISDICTION_OF_FORMATION}}, effective on the date of last signature ('Effective Date')."
- **Negotiation range.** Opening: contract with the operating entity that receives the deliverable.
  Acceptable: a parent/affiliate signs if it guarantees the operating entity's obligations. Walk-away:
  a signatory who cannot demonstrate authority to bind.
- **Red lines.** Never leave the client entity a placeholder at signature. Never let an individual
  sign "personally" for a company obligation unless a personal guarantee is intended and priced.
- **When to omit.** Never omit. If `CLIENT_LEGAL_NAME` is `UNCONFIRMED`, keep the clause and keep the
  flag — do not guess the name.

## 2. Term + pilot conversion

- **Purpose.** Define how long, and how a pilot becomes an ongoing engagement, without promising
  outcomes before proof.
- **Slots.** `PILOT_LENGTH: duration = "one calibration cycle"` · `CONVERSION_TRIGGER: str` (an
  observable event, not a result promise) · `RENEWAL_MODE: {auto|manual} = manual` ·
  `NOTICE_TO_NOT_RENEW: duration = "30 days"`.
- **Pattern.** "The initial term is the Pilot ({{PILOT_LENGTH}}). On {{CONVERSION_TRIGGER}}, the
  parties may convert to an ongoing term. Conversion is not automatic and depends on the criteria in
  the Scope Schedule, not on any promised volume or outcome."
- **Negotiation range.** Opening: pilot first, conversion on a defined, measurable trigger. Acceptable:
  a longer pilot when calibration data is thin. Walk-away: a buyer who demands committed ongoing
  volume before the pilot has produced calibration data.
- **Red lines.** The conversion trigger is an *event we can observe* (e.g., "N validated billable
  units delivered and accepted"), never "achieving [result]" phrased as a guarantee. See rule H9 —
  refuse pre-proof volume commitments.
- **When to omit.** Omit the pilot mechanics for a pure classic-retainer deal with an incumbent-warm
  buyer; keep the term and notice clauses.

## 3. Scope / sign-here schedule

- **Purpose.** The load-bearing exhibit. Renders the `TELL ↔ SCOPE ITEM ↔ PRICE LINE` bijection
  (`../../forge/references/meta-meta-map.md`) as the contract's backbone.
- **Slots.** `SCOPE_ROWS: list[{tell_ref, deliverable, acceptance_criterion, price_line_ref}]` ·
  `DEFERRED_TELLS: list[str]` (material gaps explicitly pushed to a later phase) ·
  `EXCLUSIONS: list[str] = []`.
- **Pattern.** A table: each row is one demonstrated gap → the deliverable that closes it → how the
  client accepts it → which price line pays for it. "Anything not listed here is out of scope.
  Deferred items ({{DEFERRED_TELLS}}) are noted for a later phase and are not priced in this
  Agreement."
- **Negotiation range.** Opening: every priced line traces to an evidenced tell; every material tell
  meets a line or is explicitly deferred. Acceptable: descoping a row (removes tell + line together,
  preserving the bijection). Walk-away: buyer demands a price line with no underlying gap (padding) or
  a deliverable with no acceptance criterion.
- **Red lines.** No orphan scope, no orphan tell, no orphan price line. Every deliverable has an
  acceptance criterion — "done" must be checkable, not felt.
- **When to omit.** Never. This schedule is the contract's reason to exist.

## 4. Billable-unit definition

- **Purpose.** Define the atomic thing the client pays for so precisely that a dispute has an answer.
  A vague unit is the most expensive clause in the document.
- **Slots.** `UNIT_NAME: str` · `UNIT_QUALIFIES_WHEN: list[predicate]` (each independently checkable)
  · `UNIT_LOGGED_IN: str` (system of record) · `UNIT_EXCLUDES: list[str]` (what does not count:
  duplicates, test traffic, fraud, out-of-spec) · `DISPUTE_WINDOW: duration` (bind to family 5).
- **Pattern.** "A '{{UNIT_NAME}}' is counted only when ALL of: {{UNIT_QUALIFIES_WHEN}}. It must be
  logged in {{UNIT_LOGGED_IN}}. The following never count: {{UNIT_EXCLUDES}}. Counts are disputable
  within {{DISPUTE_WINDOW}} of logging."
- **Negotiation range.** Opening: a tight qualifier list with an explicit system of record.
  Acceptable: adding a qualifier the buyer wants (usually tightens in our favor). Walk-away: a unit
  defined by the buyer's subjective judgment with no logged, checkable predicate.
- **Red lines.** The unit is always defined by observable, logged predicates — never "a good lead" or
  "a satisfied outcome." Exclusions for duplicates and fraud are always present.
- **When to omit.** Omit only for a classic retainer with no per-unit billing; then the unit of value
  is the review-cadence deliverable, defined in family 9 instead.

## 5. Dispute window

- **Purpose.** Bound the time to contest a count or an invoice, so revenue becomes final and disputes
  do not reach back indefinitely. Core doctrine in `../../forge/references/factory-schema.md`.
- **Slots.** `DISPUTE_WINDOW: duration = "10 business days"` · `DISPUTE_METHOD: str = "written notice
  with the disputed records identified"` · `UNDISPUTED_BECOMES: str = "final and payable"`.
- **Pattern.** "Either party may dispute a count or invoice within {{DISPUTE_WINDOW}} of receipt by
  {{DISPUTE_METHOD}}. Amounts not disputed within the window are {{UNDISPUTED_BECOMES}}. Disputed
  items are resolved against the system-of-record logs in the Billable-Unit clause."
- **Negotiation range.** Opening: a short, symmetric window tied to logged records. Acceptable: a
  modestly longer window for a low-procurement-maturity buyer who needs review time. Walk-away: an
  open-ended right to claw back accepted, paid units.
- **Red lines.** The window is symmetric and finite. Resolution always points back to the logged
  system of record, never to memory or re-litigation of the definition.
- **When to omit.** Never when any usage- or unit-based billing exists.

## 6. Payment terms

- **Purpose.** When money moves, in what form, and what happens when it doesn't.
- **Slots.** `INVOICE_CADENCE: {milestone|monthly|per-cycle} = monthly` · `NET_DAYS: int = 15` ·
  `DEPOSIT_OR_RETAINER: str|none` · `LATE_REMEDY: str = "pause of new work after written notice and a
  cure period"` · `EXPENSES_RULE: str = "pre-approved pass-through at cost"`.
- **Pattern.** "Provider invoices {{INVOICE_CADENCE}}. Payment is due net {{NET_DAYS}} days.
  {{DEPOSIT_OR_RETAINER}} Overdue amounts entitle Provider to {{LATE_REMEDY}}. Expenses:
  {{EXPENSES_RULE}}."
- **Negotiation range.** Opening: short net terms, a deposit or first-cycle prepayment for a new
  relationship. Acceptable: net-30 for an established buyer with clean procurement. Walk-away: net-60+
  combined with no deposit and no late remedy — that is financing the client at our risk.
- **Red lines.** Always retain a work-pause remedy for non-payment after notice + cure. Never let
  net terms exceed what the floor's working-capital assumption tolerates (see procurement red flags).
- **When to omit.** Never. Silent payment terms default to statutory rules we do not control.

## 7. Data handling + ownership

- **Purpose.** Keep the client's data theirs, define what we may do with it, and honor data law.
  Highly jurisdiction-dependent.
- **Slots.** `CLIENT_DATA_STAYS_CLIENTS: bool = true` · `PERMITTED_USE: str = "solely to perform and
  improve the contracted service for this client"` · `SECURITY_STANDARD: str = "commercially
  reasonable safeguards"` · `SUBPROCESSORS: list[str]|UNKNOWN` · `DATA_LAW_REGIME: str|UNKNOWN`
  (e.g., a privacy statute; drives whether a processing addendum is required) ·
  `RETURN_OR_DELETE_ON_END: {return|delete|both} = both`.
- **Pattern.** "Client data remains Client's property. Provider uses it {{PERMITTED_USE}} and applies
  {{SECURITY_STANDARD}}. Subprocessors: {{SUBPROCESSORS}}. On termination, Provider will
  {{RETURN_OR_DELETE_ON_END}} Client data. [[If {{DATA_LAW_REGIME}} is UNKNOWN: TBD — confirm the
  governing data-protection regime; a Data Processing Addendum may be required.]]"
- **Negotiation range.** Opening: client owns data, we hold a narrow permitted-use license, we can use
  de-identified/aggregate learnings. Acceptable: dropping the aggregate-learnings right for a
  privacy-sensitive buyer. Walk-away: buyer claims ownership of our tooling because it touched their
  data.
- **Red lines.** Client data ownership is never conceded to us and never taken from the client.
  Security obligations must be scoped to what a small firm can actually deliver — never sign an
  absolute security guarantee (see procurement SOC2 posture).
- **When to omit.** Never omit; but if `DATA_LAW_REGIME` is `UNKNOWN`, keep the clause and flag the
  addendum question rather than choosing a regime silently (H9 refusal).

## 8. IP of built systems

- **Purpose.** Separate the client's deliverable from our reusable engine, so we can serve the next
  client without re-inventing and without giving away the factory.
- **Slots.** `DELIVERABLE_IP: str = "assigned to Client on full payment"` · `BACKGROUND_IP: str =
  "Provider retains pre-existing and general-purpose tools, frameworks, and know-how"` ·
  `CLIENT_LICENSE_TO_BACKGROUND: str = "a license to use Provider background IP as embedded in the
  deliverable"` · `RESIDUALS: str = "general skills and knowledge remain usable by Provider"`.
- **Pattern.** "On full payment, {{DELIVERABLE_IP}}. {{BACKGROUND_IP}}; Client receives
  {{CLIENT_LICENSE_TO_BACKGROUND}}. {{RESIDUALS}}."
- **Negotiation range.** Opening: client owns the client-specific deliverable on payment; we keep the
  general engine. Acceptable: a time-limited exclusivity on a client-specific configuration. Walk-away:
  assignment of our background IP, framework, or the right to serve their competitors (unless a
  separately priced exclusivity is intended).
- **Red lines.** Never assign background/general-purpose IP. Deliverable IP transfers *on payment*,
  never before — it is leverage for family 6.
- **When to omit.** Omit the assignment language for a pure managed-service retainer where no distinct
  IP artifact is delivered; keep background-IP retention.

## 9. SLA + reporting cadence

- **Purpose.** Define service levels and the transparency mechanism (the dashboard is the reporting
  instrument), without promising outcomes.
- **Slots.** `RESPONSE_TIMES: map[severity→duration]` · `REPORTING_CADENCE: duration = "weekly"` ·
  `REPORTING_MECHANISM: str = "the transparency dashboard"` · `SLA_REMEDY: str = "service credits, not
  guarantees of result"` · `MAINTENANCE_WINDOWS: str|none`.
- **Pattern.** "Provider will respond within {{RESPONSE_TIMES}} by severity, report every
  {{REPORTING_CADENCE}} via {{REPORTING_MECHANISM}}, and where an SLA is missed the remedy is
  {{SLA_REMEDY}}. SLAs govern responsiveness and process, not business outcomes."
- **Negotiation range.** Opening: responsiveness SLAs with credit remedies. Acceptable: tighter
  response times for a higher tier priced accordingly. Walk-away: SLAs written as outcome guarantees
  ("N units per month or penalty") before proof.
- **Red lines.** SLAs measure *our responsiveness and process*, never a promised business result. Any
  remedy is a bounded credit, never uncapped damages.
- **When to omit.** Omit maintenance windows for a deliverable with no run-time component.

## 10. Termination + wind-down

- **Purpose.** How either side exits cleanly, and what survives.
- **Slots.** `TERMINATION_FOR_CAUSE: str = "material breach uncured after written notice and a cure
  period"` · `TERMINATION_FOR_CONVENIENCE: {yes|no} + NOTICE: duration` · `WIND_DOWN_OBLIGATIONS: str`
  (transition assistance, final invoice, data return) · `SURVIVAL: list[clause]` (payment, IP,
  confidentiality, liability, data).
- **Pattern.** "Either party may terminate for cause on {{TERMINATION_FOR_CAUSE}}.
  {{TERMINATION_FOR_CONVENIENCE}} on {{NOTICE}} notice. On termination:
  {{WIND_DOWN_OBLIGATIONS}}. The following survive: {{SURVIVAL}}."
- **Negotiation range.** Opening: cause-based termination with cure; convenience allowed on notice
  with payment for work done. Acceptable: mutual convenience termination with a fair notice period.
  Walk-away: buyer termination for convenience with no payment for work already delivered.
- **Red lines.** Work delivered and accepted is always paid. Payment, IP, confidentiality, liability,
  and data clauses always survive.
- **When to omit.** Never.

## 11. Liability cap

- **Purpose.** Bound total exposure. Jurisdiction-sensitive; the cap and carve-outs interact with
  governing law.
- **Slots.** `CAP_BASIS: str = "fees paid in the trailing [period]"` · `CONSEQUENTIAL_WAIVER: bool =
  true` · `CARVE_OUTS: list[str] = [confidentiality breach, IP infringement, gross negligence]` ·
  `GOVERNING_LAW: str|UNKNOWN`.
- **Pattern.** "Each party's total liability is capped at {{CAP_BASIS}}. Neither party is liable for
  indirect or consequential damages. Carve-outs: {{CARVE_OUTS}}. Governed by {{GOVERNING_LAW}}.
  [[If GOVERNING_LAW is UNKNOWN: TBD — confirm governing law; caps and carve-out enforceability vary
  by jurisdiction.]]"
- **Negotiation range.** Opening: cap at fees paid, mutual consequential waiver, narrow carve-outs.
  Acceptable: a modestly higher cap for a large deal, priced for the added risk. Walk-away: uncapped
  liability, or an unlimited indemnity (see procurement red flags).
- **Red lines.** Never accept uncapped liability. Never accept a one-sided consequential-damages
  waiver that binds only us. Never leave `GOVERNING_LAW` silently defaulted (H9 refusal).
- **When to omit.** Never. A missing cap defaults to unlimited exposure under most law.

## 12. Non-solicit

- **Purpose.** Protect against the client hiring away the people delivering the work.
- **Slots.** `SCOPE: str = "personnel directly involved in the engagement"` · `DURATION: duration =
  "the term plus 12 months"` · `MUTUAL: bool = true` · `BUYOUT_OPTION: str|none`.
- **Pattern.** "During {{DURATION}}, neither party will solicit for employment the other's
  {{SCOPE}}, except {{BUYOUT_OPTION}}. This is {{MUTUAL ? 'mutual' : 'one-way'}}."
- **Negotiation range.** Opening: mutual, narrow, time-bounded. Acceptable: adding a buyout option
  that converts the restriction into a fee. Walk-away: a broad non-compete restraining our right to
  serve a whole market (that is a priced exclusivity, not a non-solicit).
- **Red lines.** Keep it a non-*solicit* (hiring), never a non-*compete* (market restraint) unless
  separately negotiated and priced. Enforceability is jurisdiction-sensitive — flag for attorney.
- **When to omit.** Omit for a fully productized, no-named-personnel deliverable.

## 13. Publicity / case-study rights

- **Purpose.** Secure the right to reference the win — a compounding asset (`FACTORY/atoms.md` feeds
  the next bid's proof), balanced against the client's confidentiality.
- **Slots.** `NAME_AND_LOGO_USE: {yes|approval-required|no} = approval-required` · `CASE_STUDY_RIGHT:
  {yes|approval-required|no} = approval-required` · `CONFIDENTIALITY_OVERRIDE: bool = true` (confid.
  clause wins on conflict).
- **Pattern.** "Provider may reference Client's name and logo and publish a case study
  {{NAME_AND_LOGO_USE / CASE_STUDY_RIGHT}}, subject to Client's confidentiality rights, which control
  on any conflict."
- **Negotiation range.** Opening: approval-required reference rights (a soft yes). Acceptable: a
  logo-only right with no case study for a sensitive buyer. Walk-away: none — this is a nice-to-have,
  never a deal-breaker.
- **Red lines.** Confidentiality always overrides publicity. Never publish anything a client hasn't
  approved.
- **When to omit.** Omit freely when the buyer is confidentiality-sensitive; it is the most droppable
  clause in the library.

---

## Assembly notes

- **Selection.** Not every deal uses every family. The "when to omit" rule per family, plus the
  pricing shape chosen (`pricing-shapes.md`), decides the set. A performance-max deal always includes
  4 + 5; a classic retainer may drop 4 and lean on 9.
- **Cross-binding.** `DISPUTE_WINDOW` appears in families 4, 5, 6 — bind it once from the deal and
  render it identically everywhere (SYNTHESIS is the single source; never let one clause disagree with
  another).
- **Regeneration.** If an input slot changes, regenerate the whole contract from the library — never
  hand-edit one clause in a shipped draft (`../../forge/references/meta-meta-map.md`, functoriality).
- **Every emission** carries the standing caveat: *this is a negotiation-ready draft; the client's
  attorney must review final terms before execution.*
