# Market study, group 1: home-service trades (HVAC, plumbing, electrical, standby generators)

_Venture: velogics · Specialist: market-competition · Date: 2026-12-06 · Schema: `SCHEMA.md`_

**Conventions.** US = USD, Canada = CAD. [ASSUMPTION] FX 1 USD = 1.38 CAD (same as `03-market.md`). All arithmetic was
done in Python. Figures marked [ESTIMATE: …] are modelled, not measured. Census CBP/SUSB (api.census.gov) and ISED Canadian
Industry Statistics (ised-isde.canada.ca) **could not be fetched** in this session (the network blocks them). Business counts
therefore use IBISWorld, and the size split uses ISED figures that appeared in search snippets. A re-run with those hosts
allowed should replace row 2 with exact CBP/SUSB size-class counts.

### Shared inputs used in all four industries
- **Share of businesses with 2–50 employees, about 40%** [ESTIMATE: in ISED NAICS 2382 (building-equipment contractors, CA), 34,695 of 64,318 establishments have employees (53.9%) ([ISED 2382](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/2382)). Of those employers, 57.8% are micro (1–4 employees) and 40.5% small (5–99). I assume a third of micros have a single employee and 90% of "small" have under 50, giving 0.539 × (0.578 × ⅔ + 0.405 × 0.9) = **40.4%**. The same share is applied to the US, since IBISWorld counts average about 5 employees per business, close to the Canadian profile.]
- **Missed-call rate, 20% used in the maths.** Invoca: 27% of home-services calls go unanswered ([Invoca](https://www.invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses)). CallRail's January 2025 benchmark: 14% missed, as reported secondhand ([Stealth Agents summary](https://stealthagents.com/research/home-services-missed-call-revenue-statistics-2026)). [ESTIMATE: 20% ≈ midpoint of 14% and 27%.]
- **Recoverable share 30%** (schema default). **Annual Velogics price:** SaaS US$3,120 / C$4,308; agency US$4,680 / C$6,444.
- **Inbound calls per firm** [ESTIMATE, the weakest input; no published per-firm figure was found]. Method: a median firm in the band (~5 employees, ~3 field techs) completes ~2–2.5 jobs per tech per day over 21 days. About 40% of those jobs come from new inbound calls, divided by the trade's booking rate. This gives ~100 bookable calls/month in HVAC and plumbing, ~80 in electrical and ~40 for generator dealers. Cross-check: the implied inbound-call revenue is 60–70% of IBISWorld revenue per business (~US$1.2–1.3M).

---

## 1. HVAC, residential (NAICS 238220 heating & A/C portion; IBISWorld "Heating & Air-Conditioning Contractors", code 1945)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses (IBISWorld businesses, incl. small non-employers) | 118,433 (2025); 120,461 (2026) | 14,046 | US: [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/heating-air-conditioning-contractors-united-states/) · CA: [IBISWorld CA](https://www.ibisworld.com/canada/industry/heating-air-conditioning-contractors/1945/) (03-market cites 13,870, an older vintage). Residential-only counts are not published. |
| 2 | Share with 2–50 employees, and count | ~40% → **47,373** | ~40% → **5,618** | [ESTIMATE: shared 40.4% method above]. Total US+CA **52,991**. |
| 3 | Industry revenue; 2025–30 CAGR | ~US$138B [ESTIMATE]; CAGR ~3% [ESTIMATE] | C$17.3B (2025); CAGR ~3% [ESTIMATE] | CA: [IBISWorld CA](https://www.ibisworld.com/canada/industry/heating-air-conditioning-contractors/1945/). US [ESTIMATE: IBISWorld 604,402 HVAC employees ([IBISWorld](https://www.ibisworld.com/industry-statistics/employment/heating-air-conditioning-contractors-united-states/)) × US$228.8k revenue per employee in the plumbers industry (US$169.8B / 742,295)]. US revenue page is paywalled. CAGR [ESTIMATE: business-count growth of 1.7–2.3%/yr plus price inflation]. |
| 4 | Average ticket (range) | Repair **US$1,205** (2025); blended **US$1,600** used; installs US$8–15k | ~C$2,200 blended | Repair: [Housecall Pro, HVAC repair economics](https://www.housecallpro.com/resources/hvac-industry-trends/). Blended [ESTIMATE: 30% tune-ups at $150, 62% repairs at $1,205, 8% replacements at $10k = $1,592]. CA = US × 1.38 [ESTIMATE]. |
| 5 | LTV / repeat revenue | Maintenance agreements + 12–15-yr replacement cycle; LTV ~US$10–15k [ESTIMATE] | Same; tune-up win-back proven by a Velogics client ("180+ furnace tune-ups won back", company claim) | [ESTIMATE: 1 tune-up/yr ($150) + ~1 repair/3 yrs + one replacement over ~12 yrs]. Housecall Pro: repairs are a growing, steadier share of HVAC revenue ([HCP](https://www.housecallpro.com/resources/hvac-industry-trends/)). |
| 6 | Inbound calls per firm per month | ~100 [ESTIMATE] | ~100 [ESTIMATE] | Shared method above. After-hours calls are 9.8–14.1% of residential HVAC inbound ([ServiceTitan](https://www.servicetitan.com/toolbox/state-of-the-trades/trends/hvac-summer-after-hours-call-spike)). |
| 7 | Missed-call rate; speed to lead | 14–27%; **20% used** | same | Shared inputs (Invoca, CallRail). No HVAC-specific primary speed-to-lead study found. |
| 8 | Lead-to-job (call booking) rate | **38%** (HVAC, June) | 38% [ESTIMATE: US value applied] | [ServiceTitan booking-rate data](https://www.servicetitan.com/blog/data-call-booking-rates); top firms ~77%. |
| 9 | **Revenue lost per firm per year** | 100 × 12 × 0.20 × 0.38 × $1,600 = **US$145,920** (≈91 jobs) | × 1.38 = **C$201,370** | Calculated. ≈12% of IBISWorld revenue per business (C$1.23M in CA), which is plausible. |
| 10 | Marketing spend | ~6% of revenue (ACCA survey of 1,000+ HVACR firms); vendors say 8–12%; IRS measured advertising 0.80% (plumbing/HVAC) | same [ESTIMATE: US data applied] | ACCA figure via secondary citation ([Pipeline](https://pipelineon.com/blog/marketing-spend/)); IRS figure via [Olivier Consulting](https://christopholivierconsulting.com/?p=22560); [CallRail stats](https://callrail.com/blog/home-services-marketing-statistics). |
| 11 | Software adoption | ServiceTitan (mid-large), Housecall Pro, Jobber, FieldEdge, Service Fusion; ~40–50% of small firms on an FSM [ESTIMATE] | Jobber (Canadian) strong; same set | [ESTIMATE: no audited penetration figure found]. Vendors: [ServiceTitan](https://www.servicetitan.com/blog/data-call-booking-rates), [Housecall Pro](https://www.housecallpro.com/resources/hvac-industry-trends/). |
| 12 | AI receptionist competitors (USD) | Avoca ~$1,000–3,500+/mo (est.); Sameday $449 / $789; Jobber AI ~$29–99 add-on; HCP CSR AI (unpublished); ServiceTitan Contact Center Pro (quote); Rosie $49; Smith.ai | same (USD pricing) | [Macha on Avoca](https://www.getmacha.com/blog/avoca-ai-pricing-explained), [Sameday](https://sameday.ai/pricing), [Carly on Jobber](https://www.usecarly.com/blog/jobber-ai-receptionist/), [Allo roundup](https://www.withallo.com/blog/best-ai-phone-answering-services-for-plumbers). |
| 13 | Seasonality | Peaks Jun–Aug (cooling) and Dec–Feb (no-heat); after-hours share peaks in summer | Heating peak dominates (Nov–Mar) | [ServiceTitan](https://www.servicetitan.com/toolbox/state-of-the-trades/trends/hvac-summer-after-hours-call-spike); CA [ESTIMATE: climate]. |
| 14 | Barriers to selling AI | TCPA: FCC ruled AI voices are "artificial" for outbound calls (inbound answering is fine); two-party call-recording consent states; owners' trust in AI for urgent calls | CASL for follow-up texts/emails; PIPEDA / Quebec Law 25 | [FCC 2024 ruling](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal); owner sentiment in a [Jobber forum thread](https://community.getjobber.com/discussions/operations-forum/ai-receptionist-vs-outsourced-vs-owners/7842). |

- **ROI multiple:** recoverable US$145,920 × 30% = US$43,776/yr → **14.0× SaaS** (÷ US$3,120), **9.4× agency** (÷ US$4,680).
- **Velogics SAM:** 52,991 × C$4,308 = **C$228.3M/yr**. If ~70% of these firms are residential-focused [ESTIMATE], about C$160M.
- **Analyst note:** HVAC has the best mix of high tickets, two peak seasons and a proven Velogics case study, so the ROI is easy to sell. The main risk is crowding: Jobber, Housecall Pro and ServiceTitan now bundle AI answering into the software the shop already pays for, so Velogics must win on the site + SEO + win-back bundle, not on voice alone.

---

## 2. Plumbing (NAICS 238220 plumbing portion; IBISWorld "Plumbers", code 1946)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses (IBISWorld) | 127,324 (2025); 129,352 (2026) | 14,998 (2025) | US 2025: [Service Fusion citing IBISWorld](https://www.servicefusion.com/?p=4792); 2026: [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/plumbers-united-states/) · CA: [IBISWorld CA](https://www.ibisworld.com/canada/number-of-businesses/plumbing/1946/) |
| 2 | Share with 2–50 employees, and count | ~40% → **50,930** | ~40% → **5,999** | [ESTIMATE: shared method]. Total **56,929**. Canada averages 6.4 employees per business ([IBISWorld CA](https://www.ibisworld.com/canada/industry/plumbing/1946/)). |
| 3 | Industry revenue; CAGR | US$169.8B (May 2025 report) or US$190.6B (later page; −1.7% in 2025); 2025–30 CAGR ~2% [ESTIMATE] | C$22.4B (2025); 5.4% CAGR 2020–25; 2025–30 ~3% [ESTIMATE] | US: [IBISWorld](https://www.ibisworld.com/united-states/market-research-reports/plumbers-industry/), [IBISWorld market size](https://www.ibisworld.com/united-states/market-size/plumbers/1946) · CA: [IBISWorld CA](https://www.ibisworld.com/canada/market-size/plumbing/). Forward CAGR [ESTIMATE: half the recent trend plus inflation]. |
| 4 | Average ticket (range) | **US$650** blended [ESTIMATE]; drain clearing $125–300; repipe $4,000–15,000 | ~C$900 [ESTIMATE] | Ranges: [Housecall Pro plumbing pricing guide](https://www.housecallpro.com/resources/marketing/how-to/how-to-price-plumbing-jobs/). Blended [ESTIMATE: mostly $150–500 service calls plus some water-heater and repipe jobs. An unverified blog gives ~$315 for a basic service call]. HCP: plumbing job size +7–8% YoY in 2026 ([HCP Tradewire](https://www.housecallpro.com/resources/home-service-industry-news-tradewire-issue-45/)). |
| 5 | LTV / repeat revenue | Low contract share; repeat is emergency-driven; water-heater cycle 8–12 yrs; LTV ~US$2–4k [ESTIMATE] | same | [ESTIMATE: ~1 call per 2 yrs plus one water heater per decade]. |
| 6 | Inbound calls per firm per month | ~100 [ESTIMATE] | ~100 [ESTIMATE] | Shared method. |
| 7 | Missed-call rate | Invoca: plumbing 74% answered by a person (≈26% missed); CallRail 14%; **20% used** | same | [Stealth Agents summary of Invoca 2026 segment data](https://stealthagents.com/research/home-services-missed-call-revenue-statistics-2026); [PM Mag on missed calls](https://www.pmmag.com/articles/107694-the-hidden-cost-of-missed-calls-for-plumbers). |
| 8 | Lead-to-job (booking) rate | **43%** (highest trade); one case study 35% → 41% | 43% [ESTIMATE: US value applied] | [ServiceTitan booking rates](https://www.servicetitan.com/blog/data-call-booking-rates); [Bonney Plumbing case](https://www.servicetitan.com/blog/success-story-bonney-plumbing-contact-center-pro?utm_promo=webinar100). |
| 9 | **Revenue lost per firm per year** | 100 × 12 × 0.20 × 0.43 × $650 = **US$67,080** (≈103 jobs) | **C$92,570** | Calculated. ≈5% of revenue per business. |
| 10 | Marketing spend | IRS advertising 0.80% of receipts; agencies quote 8–15% | same [ESTIMATE] | [Olivier Consulting (IRS data)](https://christopholivierconsulting.com/?p=22560); [Pipeline](https://pipelineon.com/blog/marketing-spend/). |
| 11 | Software adoption | Same FSM set (ServiceTitan, HCP, Jobber, Service Fusion); ~40–50% [ESTIMATE] | Jobber strong | [ESTIMATE] |
| 12 | AI competitors (USD) | Rosie $49 (unlimited); Trillet $49 / 150 min; Marlie $49 / 250 min; Allo $45/user; Solvea from ~$30; Smith.ai 25 free calls then ~$3/call; Sameday $449+; ServiceTitan "AI virtual agent" | same | [Allo, plumbers](https://www.withallo.com/blog/best-ai-phone-answering-services-for-plumbers), [Solvea](https://solvea.cx/blog/best-ai-receptionist-for-plumbing), [Trillet](https://trillet.ai/blogs/best-ai-answering-service-for-trades-2026), [ServiceTitan](https://www.servicetitan.com/blog/bill-joplins-superior-plumbing-ai-virtual-agent). Prices come from vendor-affiliated roundups. |
| 13 | Seasonality | Fairly flat; winter (frozen/burst pipes) and holiday spikes | Strong Dec–Feb frozen-pipe peak | [ESTIMATE: climate; storm surges noted in AI-pricing roundups ([Sagnik](https://sagnikbhattacharya.com/blog/plumbers-ai-receptionist-cost-burst-pipe-rules))] |
| 14 | Barriers | Same as HVAC (TCPA, recording consent); emergency triage liability (floods) | CASL, PIPEDA, Law 25 | [FCC](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal) |

- **ROI multiple:** US$67,080 × 30% = US$20,124 → **6.5× SaaS**, **4.3× agency**.
- **Velogics SAM:** 56,929 × C$4,308 = **C$245.3M/yr**.
- **Analyst note:** Plumbing is the most "phone-first" trade: it has the most emergency calls, the highest documented miss rate (~26%) and the best booking rate, so the call-answering pitch is very concrete. Tickets are about 60% lower than in HVAC, though, so the ROI is a third of HVAC's. The price floor is also set by $30–49 AI tools, which makes the agency bundle harder to justify.

---

## 3. Electrical contractors (NAICS 238210; IBISWorld "Electricians", code 189)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | 251,789 (IBISWorld 2025); CBP 2023: 83,342 employer establishments (third-party citation) | 27,991 (IBISWorld 2026); 21,035 (ISED 2024 financial profile) | [IBISWorld US](https://www.ibisworld.com/industry-statistics/number-of-businesses/electricians-united-states/); CBP via [StartBusinessByState](https://startbusinessbystate.com/?p=24102) (unverified); [IBISWorld CA](https://www.ibisworld.com/canada/number-of-businesses/electricians/189/); [ISED 23821](https://ised-isde.canada.ca/app/ixb/cis/performance/23821) |
| 2 | Share with 2–50 employees, and count | ~40% → **100,716** | ~40% → **11,196** | [ESTIMATE: shared method]. Total **111,912**. In ISED 238 (all specialty trades), 61.2% of employers are micro ([ISED 238](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/238)). Cross-check: the CBP employer count (83k) suggests many IBISWorld "businesses" are one-person shops. |
| 3 | Industry revenue; CAGR | US$312.2B (Apr 2025) or US$345.1B (later page); 3.7% 5-yr CAGR; 2025–30 ~3% [ESTIMATE] | C$31.7B (2025, −2.0%/yr); C$29.8B (2026); −3.2% CAGR 2020–25; 2025–30 ~1% [ESTIMATE] | [IBISWorld US](https://www.ibisworld.com/united-states/market-research-reports/electricians-industry/); [IBISWorld CA](https://www.ibisworld.com/canada/industry/electricians/189/). Much of this is commercial/industrial (largest firm: Quanta Services). |
| 4 | Average ticket (range) | **US$600** blended [ESTIMATE]; service calls ~US$350–420 (unverified); panel upgrades / EV chargers ~US$1.5–4k [ESTIMATE] | ~C$830 [ESTIMATE] | Service-call range: [Home Service Hound](https://homeservicehound.pages.dev/blog/average-home-service-ticket-prices-2025) (methodology unverified). HCP: electrical job size +4% YoY ([HCP Tradewire](https://www.housecallpro.com/resources/home-service-industry-news-tradewire-issue-45/)). |
| 5 | LTV / repeat revenue | Low repeat for residential; electrification (EV chargers, heat pumps, panels, generators) adds upsell; LTV ~US$1.5–3k [ESTIMATE] | same | [ESTIMATE] |
| 6 | Inbound calls per firm per month | ~80 [ESTIMATE] | ~80 [ESTIMATE] | Shared method (longer jobs, ~2 per tech per day). |
| 7 | Missed-call rate | 14–27%; **20% used** | same | Shared inputs; no electrical-specific primary data found. |
| 8 | Lead-to-job (booking) rate | **41%** | 41% [ESTIMATE] | [ServiceTitan booking rates](https://www.servicetitan.com/blog/data-call-booking-rates) |
| 9 | **Revenue lost per firm per year** | 80 × 12 × 0.20 × 0.41 × $600 = **US$47,232** (≈79 jobs) | **C$65,180** | Calculated. ≈4% of revenue per business. |
| 10 | Marketing spend | IRS advertising **0.36%** of receipts (the lowest of the three trades); residential shops spend more [ESTIMATE 3–8%] | same | [Olivier Consulting (IRS data)](https://christopholivierconsulting.com/?p=22560) |
| 11 | Software adoption | ServiceTitan, HCP, Jobber, simPRO (commercial), Service Fusion; lower FSM adoption in commercial firms [ESTIMATE] | simPRO, Jobber | [simPRO stats](https://simprogroup.com/blog/electrical-industry-statistics-2026) |
| 12 | AI competitors (USD) | JustCall $29–49/user (2-seat min); Allo $45; Rosie $49; Smith.ai; generic AI receptionists | same | [JustCall, electricians](https://justcall.io/blog/best-ai-answering-services-for-electricians.html), [Allo, electricians](https://www.withallo.com/blog/best-phone-answering-services-for-electricians) |
| 13 | Seasonality | Mild; spring–summer remodel and EV peaks; storm-driven surges | Same, construction season Apr–Oct | [ESTIMATE] |
| 14 | Barriers | Same as HVAC; buyers are often commercial/GC-driven (bids, not inbound calls) | Same + CASL | [FCC](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal) |

- **ROI multiple:** US$47,232 × 30% = US$14,170 → **4.5× SaaS**, **3.0× agency**.
- **Velogics SAM:** 111,912 × C$4,308 = **C$482.1M/yr** (headline). If ~45% are residential/service-focused [ESTIMATE], about C$217M.
- **Analyst note:** Electrical has the biggest head count, but it is the weakest fit. Much of the revenue comes from commercial bid work rather than inbound calls, tickets are low, and these firms spend the least on advertising (0.36%). The headline SAM is overstated. The opening is the residential electrification niche (panels, EV chargers, generators), which overlaps with segment 4.

---

## 4. Standby generator dealers / installers (no own NAICS; mostly inside 238210 electrical and 238220 HVAC)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses (dealers) | Generac: **~9,400** residential dealers (Q3 2025, +~300 YoY). All-brand NA installers ~12,000 [ESTIMATE] → US ~11,200 | ~800 [ESTIMATE] | [Generac Q3 2025 call](https://www.insidermonkey.com/blog/generac-holdings-inc-nysegnrc-q3-2025-earnings-call-transcript-1637223/); dealer tiers ([Generac](https://www.generac.com/home-standby-generators/dealers/dealer-tiers)). [ESTIMATE: Generac × 1.3 for Kohler/Briggs/Cummins-only dealers; Canada ≈ 7% of NA given lower penetration]. |
| 2 | Share with 2–50 employees, and count | ~75% → **8,400** | ~75% → **600** | [ESTIMATE: dealers are mostly small electrical/HVAC shops; sole installers and large firms excluded]. Total **9,000**. They overlap heavily with segments 1 and 3. |
| 3 | Industry revenue; CAGR | US home standby gensets **US$3.3B** (2025, equipment), **7.9% CAGR** 2026–35 | ~C$0.32B [ESTIMATE] | [GMI US home standby](https://www.gminsights.com/industry-analysis/us-home-standby-gensets-market). CA [ESTIMATE: US × 7% × 1.38]. Installed value is about 2× the equipment value [ESTIMATE]. |
| 4 | Average ticket (range) | Install labour avg **US$5,171** (range 1,539–8,830); full project **US$10–25k**; **US$12,000** used for installs; blended per call **US$5,000** | ~C$6,900 blended | [HomeAdvisor](https://www.homeadvisor.com/cost/electrical/install-a-generator), [ConsumerAffairs](https://www.consumeraffairs.com/homeowners/whole-house-generator-installation-cost.html), [Inch Calculator](https://www.inchcalculator.com/backup-generator-cost-guide/). Blended [ESTIMATE: 40% install leads at $12k + 60% service at $400]. |
| 5 | LTV / repeat revenue | Annual maintenance plan ~US$250–400 per unit for 15–20 yrs → ~US$5k on top of the install [ESTIMATE] | same | [ESTIMATE]; the Loyalty Manager reminder fits here. |
| 6 | Inbound calls per firm per month | ~40 [ESTIMATE], spiking several-fold after outages | ~40 [ESTIMATE] | Shared method. |
| 7 | Missed-call rate | **20% used**; likely higher during outage spikes [ESTIMATE] | same | Shared inputs. |
| 8 | Lead-to-job (close) rate | **35%** [ESTIMATE: below the 38–43% trade booking rates, because installs are quoted sales] | 35% [ESTIMATE] | Anchored on [ServiceTitan](https://www.servicetitan.com/blog/data-call-booking-rates). |
| 9 | **Revenue lost per firm per year** | 40 × 12 × 0.20 × 0.35 × $5,000 = **US$168,000** (≈34 jobs, ~13 of them installs) | **C$231,840** | Calculated. |
| 10 | Marketing spend | Generac co-op/dealer programs plus own ads; ~5–8% [ESTIMATE] | same | [ESTIMATE] (Generac dealer tiers include marketing support). |
| 11 | Software adoption | Same FSM tools as the parent trade; Generac dealer portal/lead feed | same | [ESTIMATE] |
| 12 | AI competitors | No generator-specific AI receptionist found; same generic tools as HVAC/electrical ($45–$789/mo) | same | No evidence found (search). |
| 13 | Seasonality | Hurricane season Jun–Nov; winter storms; demand jumps after big outages | Ice storms (Dec–Mar), summer storms | [ESTIMATE]; Generac links demand to outage activity in its earnings calls. |
| 14 | Barriers | Brand-tier rules on dealer leads and marketing; TCPA | CASL, Law 25 | [Generac dealer tiers](https://www.generac.com/home-standby-generators/dealers/dealer-tiers) |

- **ROI multiple:** US$168,000 × 30% = US$50,400 → **16.2× SaaS**, **10.8× agency** (the highest of the four).
- **Velogics SAM:** 9,000 × C$4,308 = **C$38.8M/yr** (small, and it overlaps the HVAC and electrical SAMs; do not add them up).
- **Analyst note:** This is the best ROI per customer: high tickets, a growing market (7.9% CAGR) and outage-driven call spikes that small shops cannot staff for. It is also a neat beachhead inside HVAC and electrical. The risk is size (only ~9k firms) and dependence on Generac, whose dealer programme controls lead flow and co-marketing.

---

## Summary table (US + Canada)

| Industry | 2–50-employee firms | Avg ticket (US) | Lost per firm/yr (US) | ROI SaaS / agency | SAM (C$/yr) |
|---|---|---|---|---|---|
| HVAC | 52,991 | $1,600 | $145,920 | 14.0× / 9.4× | 228.3M |
| Plumbing | 56,929 | $650 | $67,080 | 6.5× / 4.3× | 245.3M |
| Electrical | 111,912 | $600 | $47,232 | 4.5× / 3.0× | 482.1M (≈217M residential) |
| Standby generators | 9,000 | $5,000 blended ($12k install) | $168,000 | 16.2× / 10.8× | 38.8M (overlaps) |

**Evidence quality.** Counts, revenue, booking rates, missed-call rates and generator install costs are sourced, mostly from IBISWorld and vendor data rather than government sources. Inbound calls per firm (#6), blended tickets and the 2–50 share are modelled, and #6 drives row 9 linearly: halve the calls and the losses and ROI halve too. **Sourced vs estimated: 67 source citations (50 unique links) vs 73 [ESTIMATE] tags. Roughly half of all figures are modelled.**

**To tighten next:** allow api.census.gov and ised-isde.canada.ca to get exact CBP/SUSB and ISED size-class counts for 238210 and 238220. Pull ServiceTitan's State of the Trades average-ticket data by trade.

## RESULT
STATUS: complete · CONFIDENCE: medium (counts and rates are sourced; call volume and tickets are modelled) · OUTPUT: `ideas/velogics-vertical/market-study/group-1-trades.md`
