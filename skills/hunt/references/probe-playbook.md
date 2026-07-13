# Probe playbook — the six tell lanes

One playbook per lane. Each gives: the **probes** (what to fetch/search, which public sources), what to **measure**, what to **record**, and the **boundaries** (what is out of bounds). Sweep all six unless a lane is plainly inapplicable to the `VERTICAL` — and even then, log `lane clear — [what was checked]`.

## The evidence-record format (every lane)

Every observation that could reach the tells table is logged as:

```
observation:      one factual sentence, no adjectives of judgment
URL:              the exact page/query that shows it
accessed:         yyyy-mm-dd (compliance/market findings decay — date is load-bearing)
repro-step:       the click/query a fresh agent runs to see the same thing
screenshot-able:  y | n  (y = a wedge candidate; the buyer can watch it live)
```

If any field is missing, the item is a **hypothesis**, not a tell. Record it in the quarantine section with the triage route you attempted.

## Global boundaries (bind all lanes)

- **Public sources only.** Websites, public directories, review platforms, ad libraries, government/regulator databases, app stores, cached pages, published filings. No logged-in-only data you are not entitled to, no scraping behind auth, no non-public systems.
- **No pretexting, no deception.** Do not pose as a customer, do not submit fake inquiries, quote requests, or bookings where a real transaction or a prohibited impersonation would result. Testing a funnel is allowed only through channels the business publishes for genuine public use, and only in a way a real prospect legitimately would.
- **Response-time tests via public channels only,** and never in a way that consumes staff time under false pretenses. Prefer passive signals (published SLAs, auto-responders, review complaints about slowness) over active tests.
- **Jurisdiction awareness.** Call recording, automated dialing, and unsolicited-contact rules are regulated and vary by geography (two-party-consent regions, etc.). Note `GEOGRAPHY` and do not record or automate contact where restricted. When in doubt, downgrade to a passive/documented-only probe.
- **Screenshot for the record, not for mockery.** Captures substantiate a wedge; they never ridicule.

## Lane 1 — Digital presence

**Probes.** Load the homepage + 3–4 key funnel pages. Run a public page-speed/mobile test (e.g. a public Lighthouse-style or PageSpeed tool). Check copyright year, latest blog/news date, SSL/cert status, mobile rendering, broken links/forms/cart/booking, presence of analytics/pixels in page source, structured-data/SEO tags vs. a named competitor.
**Measure.** Load time (number + tool used), mobile pass/fail, days since last content update, count of broken flows, missing tags.
**Record.** Each defect as its own row; page-speed and broken-flow tells are usually `screenshot-able y` — prime wedge material.
**Boundary.** Read page source and run public performance tools only; do not probe for vulnerabilities or attempt any input the page does not publicly invite.

## Lane 2 — Funnel and follow-up

**Probes.** Map the paths a real buyer would take: contact form, quote/booking, chat, phone, email capture. Note which exist and which are missing. Check for visible nurture (newsletter signup, remarketing pixels). Read reviews/social for complaints about slow or absent follow-up. Check published response SLAs and auto-responder behavior on legitimately public channels.
**Measure.** Which funnel stages are absent; documented response-time signals (from reviews, published SLAs); presence/absence of nurture.
**Record.** "No online booking; competitors A, B offer it [links]" — `screenshot-able y`. Response-time claims must cite a public source (a dated review, a published SLA), never a fabricated test.
**Boundary.** Do NOT submit fake inquiries to time a reply. Use published complaints and stated SLAs. If an active test is unavoidable and genuinely public, it must be a real inquiry you would honor — otherwise it is out of bounds.

## Lane 3 — Reputation

**Probes.** Pull review profiles across the platforms relevant to the vertical (general + industry-specific + app stores where applicable). Compare volume, velocity (reviews/quarter), and average rating against the named competitor set. Identify recurring complaint themes; quote verbatim with links. Check for unclaimed/unmanaged profiles and unanswered negative reviews.
**Measure.** Rating delta vs. competitors, review volume + velocity delta, count of unanswered reviews, top 2–3 recurring complaint themes.
**Record.** Verbatim complaint quotes with URL + date; rating/volume deltas as a mini-table. Unanswered-review counts are `screenshot-able y`.
**Boundary.** Quote reviews as published; never fabricate or paraphrase a complaint into something harsher. Respect that reviews are individuals' words.

## Lane 4 — Operational friction

**Probes.** Read careers/jobs pages (open roles reveal capacity gaps, churn, or growth pain). Look for manual-process tells: PDF forms to print, "call for pricing," no self-serve, limited hours vs. demand. Check hours/coverage against obvious demand patterns for the vertical.
**Measure.** Open-role count + roles that imply a gap; count of manual/analog steps in a core workflow; coverage gaps.
**Record.** "Careers page lists 4 open dispatcher roles [link, date]" — bounded inference allowed if labeled (`../../forge/references/evidence-rules.md` §3 step 4).
**Boundary.** Job posts and public pages only; do not infer internal problems as fact — label operational inferences as inferences.

## Lane 5 — Market position

**Probes.** Search share-of-voice for the core service + geography; note directory rankings. Check ad libraries (public political/commercial ad transparency libraries) for active paid presence vs. competitors. Compare feature/pricing posture where published.
**Measure.** Organic ranking for 2–3 head terms vs. competitors; running-ads y/n vs. competitors; published feature/price gaps.
**Record.** Ranking positions with the query + date (rankings drift — date matters); ad-library screenshots are `screenshot-able y`.
**Boundary.** Use public ad libraries and public SERPs; do not impute spend figures you cannot source — mark any spend estimate `EST` with basis.

## Lane 6 — Compliance and risk exposure

**Probes.** Check licensing/registration status in the relevant public regulator or agency database for `GEOGRAPHY`. Check accessibility exposure (obvious WCAG failures on key pages via public checkers), presence of privacy policy / terms / cookie surfaces, and expired certifications or seals.
**Measure.** License/registration status + expiry date; count of high-impact accessibility failures; missing legal surfaces.
**Record.** Always date these — regulatory facts decay fastest of all. Cite the exact database record URL.
**Boundary.** Read public registries and run public accessibility checkers only. Do not present a compliance *finding* as legal advice; state the observation and its source, flag `UNCONFIRMED` if the registry match is not certain, and never allege wrongdoing beyond what the public record literally shows.

## After the sweep

Score every evidenced observation with `scoring-rubric.md`. Send anything missing an evidence-record field to quarantine. Run the auto-triage ladder on unknowns before parking them for a human. Mint a **tell-pattern** atom for any signature that recurred (which probe found it, where it hid) and a **triage-route** atom for any public source that resolved an unknown.
