# Voice matrices — warmth × appetite as linguistic rules

Voice is not an adjective ("friendly," "confident") — it is a set of **sentence-level constraints** that a batch check can enforce. Select the cell = `RELATIONSHIP_WARMTH` × `CHANGE_APPETITE` before writing; the cell fixes sentence length, verb class, first-line rule, and pronoun ratio. These rules exist so a reader feels *addressed*, and so the name-swap test (SKILL.md H6) bites.

## Global forbidden lexicon (scanned in every piece — zero tolerance)

`cutting-edge · seamless · synergy · revolutionize · leverage (as verb) · game-changer · best-in-class · robust · turnkey · unlock · supercharge · "just checking in" · "quick question" · "circling back" · "touching base" · "I wanted to reach out" · "hope this finds you well"` — plus any manufactured-urgency phrase (`act now`, `limited time`, `don't miss`, fake `Re:` / `Fwd:`, invented deadlines). A term is forbidden because it is reader-agnostic filler: it survives the name-swap test, which means it is doing no work.

## Verb classes (by warmth)

- **Cold → observation verbs.** The copy *notices*, it does not *claim intimacy*: `your booking page returns…`, `three competitors now list…`, `your careers page shows…`. Present-tense, externally verifiable, subject = their thing. Banned in cold: momentum verbs implying a relationship that does not exist (`let's`, `as we discussed`, `following up on our`).
- **Warm → bridge verbs.** Reference real shared context: `you asked about…`, `we walked through…`, `the number you flagged was…`. Anchored to `{{prior_line}}`.
- **Hot → momentum verbs.** Move the deal: `the pilot is scoped`, `signing is page 4`, `your team can start Monday`. Assume the relationship; make the next action frictionless.

## Sentence-length bounds (by warmth)

| Warmth | Body ceiling | Avg sentence | Max sentence | Paragraphs |
|---|---|---|---|---|
| cold | 120 words | ≤14 words | ≤22 words | ≤3, ≤2 lines each |
| warm | 160 words | ≤16 words | ≤26 words | ≤4 |
| hot | 160 words | ≤16 words | ≤26 words | ≤4 |

Brutal brevity in cold is a feature: every extra sentence is a reason to stop reading. One idea per sentence.

## First-line rules (by warmth)

- **cold:** first line is `{{their_tell}}` — their number, their page, their gap. **Never our company name, never "I".** If the first line would survive being pasted into an email to a different company, it fails.
- **warm:** first line references `{{prior_line}}` verbatim or near-verbatim. No re-introduction.
- **hot:** first line is `{{champion}}`'s progress or the deal's next concrete step.

## Pronoun ratio (cold)

Their-company references (`your`, `{{their_org}}`, their product/page names) must **outnumber self-references (`we`, `our`, `I`) ~3:1** in cold copy. Count them; if self-references win, the copy is about us, not them — rewrite around tells. The ratio relaxes toward 1:1 in hot copy, where the relationship is real and momentum is shared.

## Change-appetite lexicon (what we may propose)

Mismatching appetite makes *us* the risk (`../../forge/references/factory-schema.md` §4.7). The cell dictates the noun we attach to the offer:
- **augment** → "your workflow, faster and standardized." Never say "redesign," "rip and replace," "transform." Verbs: `accelerate`, `standardize`, `remove the manual step`.
- **transform** → "the redesign, phased and de-risked." State kill criteria in the same breath as the ambition. Verbs: `rebuild`, `re-architect` — always paired with `phased`, `reversible`.
- **explore** → "structured discovery; you keep the findings either way." Verbs: `map`, `test`, `find out`. Never promise an outcome; promise a method and a date.

## The champion-momentum pattern (expansion / hot)

When `{{champion}}` is already winning locally, the sentence-level move is: **individual momentum → organizational standard, with fragmentation as the priced counter-risk.** Templates (fill slots):

- Momentum line: `{{champion}}'s team cut {{their_metric}} by {{cited_number}} — that's now the fastest path in {{their_org}}.`
- Fragmentation line: `Three other teams are solving the same thing differently; each month that gap widens is rework no one is tracking.`
- Standard line: `The step from "{{champion}}'s tool" to "how {{their_org}} does this" is one call — here's what standardizing looks like.`
- CTA line: `{{cta}}` = a call to make the local win the org default.

Never inflate the champion's result; the cited number is the one in SYNTHESIS or it is cut. Fake momentum is worse than none — it burns the champion's credibility inside their own org.

## Cell quick-reference

| | augment | transform | explore |
|---|---|---|---|
| **cold** | observe tell → "faster/standardized" → look | observe tell → "phased redesign, kill criteria" → look | observe tell → "structured discovery, findings kept" → look |
| **warm** | bridge to prior → acceleration proof → call/pilot | bridge → de-risked phase-1 → pilot with kill criteria | bridge → scoped discovery → call |
| **hot** | momentum → standardize the faster way → sign | momentum → next phase already scoped → sign | momentum → discovery findings → propose the build → call |

Every cell still obeys the global forbidden lexicon, the pronoun ratio (scaled by warmth), and the one-CTA rule.
