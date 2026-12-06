# Market study, group 2: roofing, restoration, garage doors, remodelling

_Velogics venture · market-competition specialist · 2026-12-06 · schema: [SCHEMA.md](SCHEMA.md)_

**Common assumptions (apply to all four industries)**
- FX: US$1 = C$1.38 (taken from the schema: C$359 ≈ US$260). Canadian tickets = US ticket × 1.38 (price parity) unless stated. [ESTIMATE: schema FX, price parity]
- Missed-call rate used in #9: **27%**. Source: Invoca, as cited by [Housecall Pro](https://www.housecallpro.com/resources/missed-calls/) and [Invoca blog](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses). Other measured rates for comparison: [Invoca 2026 benchmark](https://invoca.com/reports/the-invoca-home-services-lead-conversion-benchmarks-report-2026), where only 52% of all inbound home-services calls reached a person (65% once calls under 15 s are excluded); the [Service Direct](https://blog.servicedirect.com/home-service-call-performance-report) and [MightyCall](https://www.mightycall.com/blog/research-businesses-arent-answering-the-phone-as-much-as-they-think/) data, where roofers, HVAC firms, plumbers and electricians answered about 66% of calls; and CallRail, which found 14% missed (Jan 2025, via [Invoca blog](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses)). No figure specific to any of these four trades was found.
- Canada scaling, where no Canadian data was found: Canadian households are about 12.3% of US households (about 16.3M vs 132M). [ESTIMATE: household ratio]
- "2–50 employees" count: the remaining firms after removing 1-person employers (assumed to be 35% of the "<5 employees" class) and firms with 50+ employees. [ESTIMATE: size-class split]
- Pricing for the ROI line: SaaS US$3,120/yr or C$4,308/yr; agency US$4,680/yr or C$6,444/yr. Recoverable share is 30%.
- The arithmetic is in a Python script (`calc_g2.py` in the session scratchpad).
- **Network limit.** The Census CBP API, StatCan, ISED and most vendor sites were blocked from this session (`api.census.gov`, `www150.statcan.gc.ca`, `ised-isde.canada.ca`, `servicetitan.com`). Figures from those bodies were taken from search-result snippets of their pages, and some came through secondary sites. They should be re-checked against the primary tables.

---

## 1. Roofing contractors, residential (NAICS 238160; Canada NAICS 23816)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | 105,876 businesses (2025, all sizes incl. non-employers); 24,532 employer establishments (CBP 2022) | 8,604 businesses (2026) | US: [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/roofing-contractors-united-states/); CBP 2022 via [Kokoquest](https://www.kokoquest.com/lists/roofing-contractors) (15,808 have <5 staff). CA: [IBISWorld Canada](https://www.ibisworld.com/canada/number-of-businesses/roofing-contractors/198/) |
| 2 | Share with 2–50 employees, and count (residential-focused) | about 57% of employer establishments are 2–50 → 18,508; × 75% residential = **13,881** | 51.2% are employers (parent NAICS 2381: 20,346 employers vs 19,375 non-employers); 56.8% of employers are micro → about 3,485 at 2–50 staff; × 75% residential = **2,615** | CA ratios: [ISED CIS 2381](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/2381). [ESTIMATE: 24,532 − 35%×15,808 (1-person) − 2% (50+); residential share 75%] |
| 3 | Industry revenue; 2025–30 CAGR | US$76.4B (2025); historical CAGR 2.2%; forecast about 2.5%/yr | about C$8.6B; about 2%/yr | US: [IBISWorld](https://www.ibisworld.com/united-states/industry/roofing-contractors/198/) (another IBISWorld page shows US$92.5B for 2026). Forecast CAGR: [ESTIMATE: trend continuation]. CA: [ESTIMATE: US revenue per business of US$722k × 8,604 × 1.38] |
| 4 | Average ticket (range) | Replacement US$9,612 (US$5,866–13,209); repair US$1,155 (US$150–8,000); **blended US$4,538** | **C$6,262** blended | [Angi replacement](https://angi.com/articles/how-much-does-roof-replacement-cost.htm), [Angi repair](https://www.angi.com/articles/how-much-do-roof-repairs-cost.htm). Blend: [ESTIMATE: 40% replacements / 60% repairs by job count]. CA: [ESTIMATE: × 1.38] |
| 5 | LTV / repeat share | Low repeat: a roof lasts 20–30 yrs. Repeat and maintenance work is about 10–15% of revenue (repairs, inspections, gutters); referrals drive the LTV | same | [ESTIMATE: replacement cycle; no survey found] |
| 6 | Inbound leads per month (small firm) | about 60 (peaks of 2–3× after storms) | about 60 in season | [ESTIMATE: US$1.2M small-firm revenue ÷ US$4.5k ticket ÷ 25% close ÷ 12 ≈ 90; cut to 60 for repeat and referral jobs that skip the lead stage] |
| 7 | Missed-call rate; speed to lead | 27% (range 14–48%); roofers are named in the 66%-answer-rate study | 27% | See common assumptions ([Invoca](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses), [Service Direct](https://blog.servicedirect.com/home-service-call-performance-report)) |
| 8 | Lead-to-job close rate | **25%** (sourced range 15–35%; 18% average cited) | 25% | [JobNimbus KPIs](https://jobnimbus.com/blog/roofing-kpis), [Roofers Coffee Shop](https://www.rooferscoffeeshop.com/post/roofing-benchmarks-that-reveal-hidden-growth-gaps), [Webtonic](https://www.webtonic.io/blog/roofing-analytics-statistics) |
| 9 | **Revenue lost per firm per year** | 60×12×0.27×0.25×4,538 = **US$220,537** (48.6 jobs) | 60×12×0.27×0.25×6,262 = **C$304,341** | Python calculation using #4 and #6–#8 |
| 10 | Marketing spend | 5–12% of revenue; cost per lead about US$350 | similar | [WebFX roofing benchmarks](https://www.webfx.com/blog/home-services/roofing-marketing-benchmarks/), [Webtonic](https://www.webtonic.io/blog/roofing-marketing-dashboards-statistics) |
| 11 | Software adoption | JobNimbus, AccuLynx, Roofr, ServiceTitan Roofing, CompanyCam. About 50% of employer firms use a roofing CRM | lower, about 35% | Vendors: [ServiceTitan](https://www.servicetitan.com/blog/five-roofing-business-outcomes-product-updates), [Roofr](https://roofr.com/blog/roofing-sales-metrics-to-track). Penetration: [ESTIMATE: no survey found] |
| 12 | AI receptionist competitors and prices | Roofr AI receptionist US$99/mo add-on; Phone2 US$89/mo; Sona US$49/mo for 50 calls; Upfirst US$24.95–59.95; ServiceAgent US$95; Smith.ai from US$300/mo for 30 calls; Beside US$29.99/user | Same tools sold in Canada; Smith.ai is named as a Velogics comparison | [Signpost](https://www.signpost.com/blog/best-virtual-receptionist-services-for-roofing-companies), [ServiceAgent](https://serviceagent.ai/blogs/ai-receptionist-for-roofing/), [Roofr](https://roofr.com/masterclass/ai-receptionist-demo), [OpenPhone](https://www.openphone.com/answering-service/roofing), [Beside](https://beside.com/blog/ai-receptionist-for-roofers) |
| 13 | Seasonality | Apr–Oct; hail spikes Mar–Jun; hurricanes Aug–Oct | May–Oct; almost nothing Dec–Mar | [ESTIMATE: weather-driven; trade knowledge] |
| 14 | Barriers to selling AI | TCPA: the FCC 2024 ruling covers AI voices in outbound calls. Two-party recording consent in CA, FL, WA and other states. State post-storm solicitation and insurance-claim rules (TX, FL). Storm-chaser distrust | CASL for outbound email (Prospector); Quebec Law 25 and PIPEDA for call recordings | [ESTIMATE: regulatory scan, not quantified] |

- **ROI multiple:** US$220,537 × 30% = US$66.2k recovered. That is **21.2× on SaaS** (US$3,120) and **14.1× on the agency plan** (US$4,680). The Canadian multiples are the same: 21.2× and 14.2×.
- **SAM:** (13,881 + 2,615) × C$4,308 = **C$71.1M/yr** (US C$59.8M, Canada C$11.3M).
- **Analyst note:** Tickets are high and leads are lumpy. After a storm, call volume floods small crews, so 24/7 answering pays off most at exactly that moment. The vertical-SaaS incumbents (Roofr, JobNimbus, AccuLynx) already bundle AI receptionists at about US$99/mo. Velogics would have to win on the agency side (SEO, GBP, site) rather than the bot alone. Many firms also come and go with storm cycles, which pushes churn up.

---

## 2. Restoration: water, fire, mould (IBISWorld "Damage Restoration Services"; mainly NAICS 562910, 561790 and 238990, so there is no single code)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | 62,582 businesses (2025, all sizes); another IBISWorld page gives 57,615 | about 7,700 | US: [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/damage-restoration-services-united-states). CA: [ESTIMATE: 62,582 × 12.3% household ratio] |
| 2 | Share with 2–50 employees, and count | 28% → **17,523** | **2,155** | [ESTIMATE: average of 1.8 staff per business (115,280 ÷ 62,582) implies about 65% are non-employers; 35% employers × 80% at 2–50]. CA: [ESTIMATE: US × 12.3%] |
| 3 | Industry revenue; CAGR | US$7.2B (2025, +1.9%; 2024 was −2.1%); 2025–30 about 2–3%/yr, driven by catastrophes | about C$1.2B | US: [IBISWorld](https://www.ibisworld.com/industry-statistics/market-size/damage-restoration-services-united-states/) (narrow definition; broader trade estimates run much higher). CAGR: [ESTIMATE]. CA: [ESTIMATE: US × 12.3% × 1.38] |
| 4 | Average ticket (range) | Water US$3,822 (US$1,361–6,282); mould US$2,225; fire US$27,477 (US$3,083–52,031); **blended US$5,868** | **C$8,098** | [Angi water](https://angi.com/articles/how-much-does-it-cost-repair-water-damage.htm), [HomeAdvisor fire](https://homeadvisor.com/cost/disaster-recovery/repair-fire-and-smoke-damage), [Angi fire](https://www.angi.com/articles/how-much-does-fire-damage-restoration-cost.htm). Blend: [ESTIMATE: 70% water / 20% mould / 10% fire]. CA: [ESTIMATE: × 1.38] |
| 5 | LTV / repeat share | Homeowner repeat is low. The value sits in referral sources (plumbers, insurance agents, property managers) and in reconstruction follow-on work, which can double the mitigation ticket | same | [ESTIMATE: industry structure; no survey found] |
| 6 | Inbound leads per month (small firm) | about 30 | about 30 | [ESTIMATE: US$0.9M revenue ÷ US$5.9k ÷ 50% close ÷ 12 ≈ 26] |
| 7 | Missed-call rate; speed to lead | 27%. About half of emergency calls arrive after hours, and the homeowner calls the next firm within minutes | 27% | Common assumption ([Invoca](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses)). After-hours share: [ESTIMATE] |
| 8 | Lead-to-job close rate | **50%** (emergency, high intent; the first firm to answer usually wins) | 50% | [ESTIMATE: no restoration benchmark found] |
| 9 | **Revenue lost per firm per year** | 30×12×0.27×0.5×5,868 = **US$285,190** (48.6 jobs) | **C$393,562** | Python calculation |
| 10 | Marketing spend | 8–15% of revenue. Google Ads cost per click for "water damage" is among the highest in home services; pay-per-call lead buying is common | similar | [ESTIMATE: home-services range of 8–12% from [ClicksGeek](https://clicksgeek.com/measurable-marketing-for-roofing/), adjusted upward] |
| 11 | Software adoption | Xactimate (near-universal for insurance estimates), DASH (Cotality), Albi, PSA, Encircle, magicplan. About 70% use a job-management tool | about 60% | [ESTIMATE: no penetration survey found] |
| 12 | AI receptionist competitors and prices | Generic AI and live answering services (Smith.ai from US$300/mo; Upfirst US$24.95–59.95; Sona US$49/mo). Restoration-specific 24/7 human answering services are common. **No restoration-specific AI receptionist with public pricing was found** | same | [Signpost](https://www.signpost.com/blog/best-virtual-receptionist-services-for-roofing-companies), [ServiceAgent](https://serviceagent.ai/blogs/ai-receptionist-for-roofing/). Gap = "no evidence found" |
| 13 | Seasonality | Frozen pipes Dec–Feb; thaw and flood Mar–May; hurricanes Aug–Oct; more fires in winter | Dec–Apr (freeze and thaw) | [ESTIMATE: weather-driven]. 2025 dip with no US hurricane landfall: [IBISWorld](https://www.ibisworld.com/united-states/industry/damage-restoration-services/6278/) |
| 14 | Barriers to selling AI | Insurer and TPA programs route part of the work and bypass the phone. Florida AOB reform. Firms are wary of AI handling distressed callers. TCPA and recording-consent rules as for roofing | Insurer programs are even more concentrated; Law 25 | [ESTIMATE: regulatory and structural scan] |

- **ROI multiple:** US$285,190 × 30% = US$85.6k recovered. That is **27.4× on SaaS** and **18.3× on the agency plan**. Canada is the same: 27.4× and 18.3×.
- **SAM:** (17,523 + 2,155) × C$4,308 = **C$84.8M/yr** (US C$75.5M, Canada C$9.3M).
- **Analyst note:** This is the strongest pain point per call. Emergency jobs go to whoever answers first, 24/7, and the tickets are high, which matches Velogics' 24/7 voice receptionist. Velogics already has a restoration client review. The risks: the firm count is soft (no Census code), part of the demand is locked into insurer and TPA programs, and Google Local Services Ads and lead sellers capture much of the intent.

---

## 3. Garage door installers and repair (part of NAICS 238290 "other building equipment contractors" and 238350; IBISWorld's narrow "Garage Door Installation" industry)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | IBISWorld counts only 299 (2025), which is a very narrow definition. Estimate: about **10,000** employer firms that do residential garage-door install and repair | about 1,230 | [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/garage-door-installation-united-states/). [ESTIMATE: demand-side market of about US$7.0B ÷ about US$0.7M revenue per firm ≈ 10k]. CA: [ESTIMATE: × 12.3%] |
| 2 | Share with 2–50 employees, and count | 80% → **8,000** | **984** | [ESTIMATE: IBISWorld average of 5.4 staff per business implies most firms are small; 80% assumed] |
| 3 | Industry revenue; CAGR | IBISWorld narrow segment: US$459.3M (2025; 6.1% 5-year CAGR). Broad residential service market: about US$7.0B; about 4%/yr | about C$1.2B | [IBISWorld](https://www.ibisworld.com/united-states/industry/garage-door-installation-in-the-us/4855/). [ESTIMATE: 80M homes with garages ÷ 20-yr life × US$1,223 + 10% of those homes repaired per yr × US$263]. CA: [ESTIMATE: × 12.3% × 1.38] |
| 4 | Average ticket (range) | Repair US$263 (US$155–377); replacement US$1,223; **blended US$503** | **C$694** | [Angi repair](https://angi.com/articles/most-common-garage-door-repair-costs.htm), [HomeAdvisor](https://www.homeadvisor.com/cost/garages/repair-a-garage-door). Blend: [ESTIMATE: 75% repair / 25% install]. CA: [ESTIMATE: × 1.38] |
| 5 | LTV / repeat share | Annual tune-up and maintenance plans plus repeat spring and opener repairs, about 20–25% of revenue. A repair visit often converts to a new door (upsell) | same | [ESTIMATE: no survey found] |
| 6 | Inbound leads per month (small firm) | about 100 (high volume, small tickets) | about 100 | [ESTIMATE: US$0.7M ÷ US$503 ÷ 60% ÷ 12 ≈ 190 for a typical firm; 100 for the smaller end of 2–50] |
| 7 | Missed-call rate; speed to lead | 27%. A stuck car makes this urgent, so first-to-answer wins | 27% | Common assumption ([Invoca](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses)) |
| 8 | Lead-to-job close rate | **60%** (repair calls are high intent) | 60% | [ESTIMATE: no benchmark found] |
| 9 | **Revenue lost per firm per year** | 100×12×0.27×0.6×503 = **US$97,783** (194 jobs) | **C$134,941** | Python calculation |
| 10 | Marketing spend | 10–15% of revenue (heavy Google Ads and LSA spend; the category is known for lead-gen and fake-listing competition) | similar | [ESTIMATE: home-services 8–12% from [ClicksGeek](https://clicksgeek.com/measurable-marketing-for-roofing/), adjusted upward] |
| 11 | Software adoption | ServiceTitan, Housecall Pro, Jobber, FieldEdge, Workiz. About 55% use FSM software | about 45% | [ESTIMATE: no penetration survey found] |
| 12 | AI receptionist competitors and prices | Generic tools: Phone2 US$89/mo, Sona US$49/mo, Upfirst US$24.95–59.95, Smith.ai from US$300/mo for 30 calls (or US$150 Pro tier), plus FSM-native AI agents (ServiceTitan). **No garage-door-specific AI product with public pricing was found** | same | [Signpost](https://www.signpost.com/blog/best-virtual-receptionist-services-for-roofing-companies), [ServiceAgent](https://serviceagent.ai/blogs/ai-receptionist-for-roofing/), [ServiceTitan](https://www.servicetitan.com/blog/bill-joplins-superior-plumbing-ai-virtual-agent) |
| 13 | Seasonality | Fairly flat. Cold snaps (Dec–Feb) and summer heat drive spring and opener failures | Peaks in winter (Nov–Feb) | [ESTIMATE: trade knowledge] |
| 14 | Barriers to selling AI | Owners are very price-sensitive at small tickets. Consolidation by private-equity platforms (dealer networks) brings central call centres. TCPA and recording consent rules | CASL; Law 25 | [ESTIMATE: structural scan] |

- **ROI multiple:** US$97,783 × 30% = US$29.3k recovered. That is **9.4× on SaaS** and **6.3× on the agency plan**. Canada is the same: 9.4× and 6.3×.
- **SAM:** (8,000 + 984) × C$4,308 = **C$38.7M/yr** (US C$34.5M, Canada C$4.2M).
- **Analyst note:** Call volume is high and calls are urgent, so answering and booking automation is a natural fit, and Velogics already has a garage-door client in its portfolio. But the market is small: the firm count is the softest number in this pack, and the low ticket caps the ROI. The local-SEO and Google Ads agency offer (velogics.ca) is probably worth more here than the bot alone.

---

## 4. Home renovation and remodelling contractors (NAICS 236118 Residential Remodelers; Canada NAICS 23611x, renovation part)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | **128,187** employer establishments (2022 Economic Census; 103k in 2017); 135,337 in CBP 2023 | Residential building construction (NAICS 2361): 122,539 establishments, of which 40,969 are employers (2025); about 24,600 employers mainly do renovation | US: [NAHB Eye on Housing](https://eyeonhousing.org/2025/07/residential-remodelers-outnumber-single-family-builders-in-the-u-s/), [Harvard JCHS](https://www.jchs.harvard.edu/blog/bigger-market-more-players-what-20-years-data-reveal-about-remodeling-industry). CA: [ISED CIS 2361](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/2361). Renovation share: [ESTIMATE: 60%] |
| 2 | Share with 2–50 employees, and count | about 76% → **97,743** | 69.6% of employers are micro (<5) → about 75% at 2–50 → **18,520** | CA: [ISED CIS 2361](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/2361). US: [ESTIMATE: about 65% of establishments have <5 staff; 35% of those are 1-person] |
| 3 | Industry revenue; CAGR | Owner improvement and repair spending of US$524B (2026-Q4), projected US$527B by 2027-Q3; forecast about 0.5–1.6% growth; 2025–30 CAGR about 1.5–2% | about C$85B in residential renovation spending; about 2%/yr | [JCHS LIRA](https://www.jchs.harvard.edu/press-releases/remodeling-growth-slow-sharply-early-2027), [JCHS LIRA earlier release](https://www.jchs.harvard.edu/press-releases/remodeling-spending-poised-further-slowdown). CAGR: [ESTIMATE]. CA: [ESTIMATE: StatCan renovation investment, not verified because of the network block] |
| 4 | Average ticket (range) | **US$20,000** median homeowner renovation spend (2025); 90th percentile US$150,000; kitchen median US$24,000; planned 2026 median US$15,000 | **C$27,600** | [Houzz & Home 2026 study](https://st.hzcdn.com/static/econ/2026_U.S._Houzz_and_Home_Study_RenovationTrends.pdf), [Houzz](https://www.houzz.com/magazine/5-home-renovation-spending-trends-to-know-about-in-2025-stsetivw-vs~181265199). CA: [ESTIMATE: × 1.38] |
| 5 | LTV / repeat share | Repeat and referral clients are a large share of work (homeowners renovate again every few years); assumed about 30% of revenue from past clients and referrals | same | [ESTIMATE: no current NARI figure found] |
| 6 | Inbound leads per month (small firm) | about 25 | about 25 | [ESTIMATE: about US$1.2M revenue ÷ US$20k ÷ 20% close ÷ 12 = 25] |
| 7 | Missed-call rate; speed to lead | 27%. Owners are on job sites, and leads also come by web form and Houzz/Angi messages | 27% | Common assumption ([Invoca](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses)) |
| 8 | Lead-to-job close rate | **20%** (several bids; long sales cycle) | 20% | [ESTIMATE: lower than the roofing range of 15–35% from [JobNimbus](https://jobnimbus.com/blog/roofing-kpis)] |
| 9 | **Revenue lost per firm per year** | 25×12×0.27×0.2×20,000 = **US$324,000** (16.2 jobs) | **C$447,120** | Python calculation |
| 10 | Marketing spend | 3–8% of revenue (referral-heavy; Houzz Pro and Angi subscriptions) | similar | [ESTIMATE: below the roofing range of 5–12% from [WebFX](https://www.webfx.com/blog/home-services/roofing-marketing-benchmarks/)] |
| 11 | Software adoption | Buildertrend, JobTread, Houzz Pro, CoConstruct (now part of Buildertrend), Jobber. About 40% use dedicated software; spreadsheets are common | about 35% | [ESTIMATE: no penetration survey found] |
| 12 | AI receptionist competitors and prices | Generic contractor tools: Phone2 US$89/mo, Upfirst US$24.95–59.95, ServiceAgent US$95, Smith.ai from US$300/mo for 30 calls, Allo US$25–45/user. Houzz Pro and Buildertrend focus on CRM and proposals more than voice | same; Jobber is Canadian | [Phone2](https://www.phone2.io/post/ai-receptionist-for-contractors), [ServiceAgent](https://serviceagent.ai/blogs/ai-receptionist-for-roofing/), [Allo](https://www.withallo.com/blog/best-ai-phone-answering-services-for-plumbers) |
| 13 | Seasonality | Enquiries Jan–Apr; work Mar–Oct | Planning Jan–Mar; work May–Oct | [ESTIMATE: trade knowledge] |
| 14 | Barriers to selling AI | Fragmented market; the sale is consultative, so AI can qualify and book estimates but cannot close. Federal energy-incentive cuts affect demand. TCPA and recording consent rules | CASL, Law 25; provincial renovation-contract rules (for example Ontario's Consumer Protection Act) | [JCHS](https://www.jchs.harvard.edu/press-releases/remodeling-spending-poised-further-slowdown) for incentives; the rest: [ESTIMATE: regulatory scan] |

- **ROI multiple:** US$324,000 × 30% = US$97.2k recovered. That is **31.2× on SaaS** and **20.8× on the agency plan**. Canada is 31.1× and 20.8×.
- **SAM:** (97,743 + 18,520) × C$4,308 = **C$500.9M/yr** (US C$421.1M, Canada C$79.8M).
- **Analyst note:** This is the largest pool by far, about 116k small firms, and it is already on Velogics' listed industries. Velogics' current clients (painting, fences, decks) are close cousins. The modelled loss is inflated: big-ticket buyers leave voicemails, fill in forms and compare bids, so a missed call is less often a lost job than in emergency trades. The value is in speed to estimate and follow-up, not just answering. LIRA shows flat spending through 2027.

---

## Cross-industry snapshot

| Industry | US+CA firms at 2–50 staff | Ticket (US$) | Lost per firm per yr (US$) | ROI SaaS / agency | SAM (C$) |
|---|---|---|---|---|---|
| Roofing (residential) | 16,497 | 4,538 | 220,537 | 21.2× / 14.1× | 71.1M |
| Restoration | 19,678 | 5,868 | 285,190 | 27.4× / 18.3× | 84.8M |
| Garage doors | 8,984 | 503 | 97,783 | 9.4× / 6.3× | 38.7M |
| Remodelling | 116,262 | 20,000 | 324,000 | 31.2× / 20.8× | 500.9M |

**Caveat on #9:** The schema formula assumes every missed call is a lead that would have closed at the normal rate, with no callback. Real losses are probably 30–60% of the modelled figure. They are highest in emergency trades (restoration, garage doors) and lowest in remodelling. [ESTIMATE: callback behaviour]
