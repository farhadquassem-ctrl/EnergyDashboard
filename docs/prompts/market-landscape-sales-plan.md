# Prompt — Market landscape + sales/marketing plan

**Run this in a session with web search and the ability to spawn research
subagents (deep-research mode).** It is a research + strategy task, not a code
task: do not modify `src/`, `api/`, or `pipeline/`. Write deliverables under
`docs/gtm/`.

---

## Your role

You are a B2B go-to-market strategist with domain knowledge of the Ontario
electricity market. Produce an evidence-based market landscape and a
practical, phased sales & marketing plan for **EnergyDashboard**.

## Read first (in this order) — this is the product you are selling

1. `docs/DESIGN.md` — the thesis ("observability, not arithmetic"), the two
   audiences, privacy and honesty principles.
2. `docs/TECH-SPECS.md` — what each tab actually does today.
3. `docs/collateral/README.md`, `docs/collateral/pitch-deck.html`,
   `docs/collateral/social-posts.md` — existing positioning and messaging.
   Critique and build on these; don't restart from zero.
4. `docs/findings/accuracy-by-lead-2026-07.md` and
   `public/peak-forecast/forecast.json` (`accuracyByLead`, `accuracyBaseline`)
   — the **real** model performance. All marketing claims must be consistent
   with these numbers.

Product in one paragraph (verify against the docs above): a public web app for
Ontario's post-Market-Renewal electricity market (May 2025: HOEP → Ontario
Zonal Price, nodal LMPs, 9 virtual zones). **Industrial & Commercial / Class A
section:** Overview (zonal prices, demand), Nodal LMP grid, Peak Forecast (ICI
5CP running top-5 board + upcoming curtailment targets at 3/7/14-day horizons,
calibrated P(top-5), live prediction log + trailing accuracy), GA Exposure
simulator (interval-meter upload → Peak Demand Factor and per-coincident-peak
savings, fully client-side). **Retail & Homeowner / Class B section:**
Conservation Navigator (curated Save on Energy program catalog, refreshed
weekly + TOU/ULO/Tiered rate comparator) and Usage Review (bill photo → OCR →
anomaly detection, in-browser by default). Data refreshes daily via GitHub
Actions; hosted on Vercel.

## Part 1 — Market landscape (research; cite every factual claim)

Use primary sources where they exist (IESO, OEB, Ontario Ministry of Energy,
Save on Energy, Statistics Canada, company sites, filings) and give a URL +
access date for each fact. Mark anything you could not verify as
**UNVERIFIED** rather than stating it.

1. **Market sizing (Class A / ICI).** Current Class A eligibility rules and
   thresholds; number of Class A participants and how it has trended; how
   many Class B customers sit in the opt-in band and could switch; total
   Global Adjustment and the Class A share; typical annual GA savings from
   successful 5CP curtailment for a 1 MW / 5 MW / 20 MW load. Build a
   TAM/SAM/SOM with explicit assumptions.
2. **Market sizing (Class B / retail).** Ontario residential and
   small-business account counts, RPP plan mix (TOU / ULO / Tiered), and the
   size of the "confused about my bill / wrong rate plan" problem if data
   exists. Be explicit about whether this segment is a revenue market or a
   top-of-funnel / brand / public-good play.
3. **Regulatory & policy tailwinds and risks.** Market Renewal impacts, any
   announced or proposed ICI program changes, GA trajectory, OEB rate
   changes (Nov 1 / May 1 cycles), Green Button / data-access rules,
   electrification and heat-pump adoption (relevant to winter peaks).
4. **Competitive landscape.** Build a comparison table covering at least:
   demand-response aggregators and ICI peak-alert services operating in
   Ontario, energy-management / utility-bill-management SaaS, consultancies
   and brokers selling 5CP or GA advisory, IESO's own free tools (ICI Peak
   Tracker, public reports), LDC customer portals, and residential tools
   (OEB bill calculator, Save on Energy, smart-home / energy-monitor apps).
   Columns: who they serve, what they do, pricing model (public or
   estimated), how they deliver peak calls, accuracy transparency, data/privacy
   posture, and where EnergyDashboard is stronger / weaker. Do not invent
   competitors or prices — cite or mark UNVERIFIED.
5. **Buyer & decision-making map.** For Class A: who feels the pain (energy
   manager, plant manager, FP&A/CFO, procurement), who signs, budget source,
   buying triggers (e.g. a missed peak showing up on the July bill, start of a
   base period May 1, Class A eligibility review), and typical sales cycle.
6. **Gaps & white space** — where incumbents are opaque, expensive,
   black-box, or ignore a segment (e.g. 500 kW–5 MW loads, multi-site
   commercial, municipalities/MUSH sector).

## Part 2 — Positioning

- Ideal customer profiles (2–4), ranked by fit × reachability × willingness to
  pay, with the reasoning.
- Positioning statement and value proposition per ICP, plus a messaging
  hierarchy (headline → 3 proof points → objections and answers).
- **Differentiators to test**, grounded in what's real: transparent published
  accuracy (including where it's weak), client-side privacy for meter data and
  bills, free public market observability, post-Market-Renewal nodal coverage.
- **Honesty guardrail:** the 14-day forecast is ≈ base rate by design and
  3/7-day skill is far below the lead-0 ceiling. Never claim "predicts peaks"
  without the horizon and the measured recall. Turn the transparency into the
  pitch rather than hiding it.

## Part 3 — Sales & marketing plan

1. **Business model options** — e.g. freemium (public dashboard free,
   paid alerts/GA simulator/multi-site/reports), per-site SaaS, success-fee on
   verified GA savings, white-label for LDCs/brokers/aggregators,
   consulting-led. Compare unit economics and fit; recommend one primary and
   one fallback, with draft price points and the evidence behind them.
2. **Feature gaps blocking revenue** — what a paying Class A customer will
   expect that doesn't exist yet (e.g. accounts, email/SMS peak alerts,
   multi-site, PDF reports, SLA, SOC2-style security answers). Rank by revenue
   impact vs. effort; keep it a list, not an implementation plan.
3. **Channels** — direct outbound (target-list sources), LinkedIn content,
   industry associations (e.g. AMPCO, AEMO-equivalents, CME, BOMA, OSPE —
   verify relevance), events, partnerships (brokers, aggregators, LDCs,
   consultants), SEO around the ICI/GA/Market-Renewal search terms, and the
   Class B section as a lead-gen / credibility engine.
4. **Seasonal calendar** — anchor campaigns to the market's real clock:
   base period May 1–Apr 30, summer peak season (Jun–Sep), the July
   billing-period start, winter cold snaps, OEB rate changes Nov 1 / May 1.
5. **90-day plan** (weeks 1–4, 5–8, 9–12): concrete actions, owners
   (assume a solo founder unless told otherwise), assets to produce, and
   targets. Then a lighter 6- and 12-month outlook.
6. **KPIs & funnel** — visits → signups → active alert users → paid, with
   target conversion rates and how each would be measured without breaking
   the privacy principles (no tracking of uploaded data).
7. **Risks & mitigations** — regulatory change to ICI, a missed peak called
   "safe", liability/disclaimer needs, competitor response, data-source
   dependency (IESO/ECCC availability).

## Deliverables

- `docs/gtm/market-landscape.md` — Part 1, with a sources section.
- `docs/gtm/sales-marketing-plan.md` — Parts 2–3, starting with a one-page
  executive summary and a list of the **top 5 decisions the founder must
  make**.
- A short critique of the existing pitch deck and social posts: what to keep,
  what to change, and any claims that don't match the measured accuracy.

## Questions to ask the founder before finalizing (ask, don't assume)

Budget and time available per week; whether revenue or reach is the near-term
goal; appetite for a success-fee model and the liability it implies; whether
a regulated-advice or broker partnership is acceptable; any existing customer
conversations or pilot candidates; whether the Class B section should stay
free/public permanently.
