# Market study, group 3: current client industries + one adjacent (US + Canada)

_Velogics venture, sprint `velogics-vertical`. Prepared 2026-12-06 by the market-competition specialist._
_Schema: `SCHEMA.md`. US figures in USD, Canadian figures in CAD. FX used: 1 USD = 1.38 CAD [ESTIMATE: implied by the schema's C$359 ≈ US$260]._

**Read this first (method and data limits)**
- The Census CBP/SUSB API (api.census.gov) and ISED Canadian Industry Statistics (ised-isde.canada.ca) **could not be reached from this session's network**. Employment-size splits (metric #2) are therefore estimates applied to sourced business counts. If those hosts are allowed, #2 can be replaced with exact CBP `EMPSZES` and ISED size-band counts.
- IBISWorld business counts are inconsistent across page editions. IBISWorld US counts for painting (≈231–244k), landscaping (≈556–693k) and fence (313k) include non-employers and sole proprietors. Where possible this pack uses an employer-establishment count, then applies a 2–50 employee share.
- Metrics #6–#8 (leads per month, missed rate, close rate) have no trade-association benchmark for these verticals. The leads are estimates anchored on vendor CPL/ad-spend examples. The missed-call rate is Invoca's 27% for home services. For event planning the equivalent is the "unanswered or slow inquiry" rate, because leads come mostly from web forms, Instagram DMs, email and marketplaces, not phone.
- Lost revenue (#9) follows the schema formula. It is a gross figure (some missed leads call back or go elsewhere anyway), and the 30% recoverable share in the ROI line corrects for this.
- Canadian #6–#8 use the same rates as the US [ESTIMATE: no Canadian data found]. Canadian tickets are US × 1.38 [ESTIMATE: FX only, no price-level adjustment].

---

## 1. Fence contractors (NAICS 238990 "All other specialty trade contractors", part; IBISWorld "Fence Construction in the US" OD-2022)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | 6,787 businesses (2025). IBISWorld's other edition gives 313,426, which is implausible as a fence-specialist count. | ≈2,332 fence contractors (directory listings, Aug 2025, 39% in Ontario) | US: [IBISWorld fence construction, businesses](https://www.ibisworld.com/united-states/number-of-businesses/fence-construction/2022) · CA: [poidata.io](https://poidata.io/report/fence-contractor/canada). Fence work has no separate StatCan NAICS line. |
| 2 | Share with 2–50 employees, and count | 75% → **≈5,090** | 55% → **≈1,283** | [ESTIMATE: US IBISWorld count is mainly employer firms, so a high share. The CA directory includes owner-operators, so a lower share.] US is likely understated: directory density at Canada's per-capita rate would imply ≈19–20k US listings. |
| 3 | Industry revenue; 2025–30 CAGR | US$20.5bn (2025); 5-year history +3.8%/yr; 2026 flat to slightly down (US$20.0–20.4bn) → **≈1.5% CAGR** 2025–30 | **≈C$2.8bn** | US revenue: [IBISWorld market size](https://www.ibisworld.com/united-states/market-size/fence-construction/2022). CAGR: [ESTIMATE: IBISWorld 2026 dip, then housing-linked growth]. CA: [ESTIMATE: US × 10% × 1.38 FX]. |
| 4 | Average ticket (range) | **US$3,211** (range $1,760–$4,500; $6–$50 per linear ft) | **≈C$4,430** | [Angi fence installation cost](https://angi.com/articles/how-much-does-fence-installation-cost.htm) · CA [ESTIMATE: FX] |
| 5 | LTV / repeat share | Low repeat: fences last 15–20+ yrs. About 10–15% of revenue from repairs, gates and stain. Value comes from referrals. | same | [ESTIMATE: product lifespan; no survey found] |
| 6 | Inbound leads per month (small firm) | **35** (peak 50+, winter <15) | 35 | [ESTIMATE: an ad budget of $3–5k/mo at a home-services CPL of ~$100–175 (painting benchmark below) gives ≈20–30 paid leads, plus referrals and GBP] |
| 7 | Missed-call rate; speed-to-lead | **27%** of calls to home-services businesses go unanswered (CallRail 14%; MightyCall 34%) | 27% | [Invoca](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses) · [MightyCall](https://www.mightycall.com/blog/research-businesses-arent-answering-the-phone-as-much-as-they-think/) · CA [ESTIMATE: same rate] |
| 8 | Lead-to-job close rate | **25%** | 25% | [ESTIMATE: in line with painting's ≈20% for advertised leads and 30–40% bid-to-close (below)] |
| 9 | **Revenue lost per firm per year** | 35 × 12 × 0.27 × 0.25 × $3,211 = **US$91,000** | 35 × 12 × 0.27 × 0.25 × C$4,431 = **C$125,600** | Calculated from #4, #6, #7 and #8 |
| 10 | Marketing spend | 5–8% of revenue | same | [ESTIMATE: close to painting's sourced 3–15% range; no fence survey found] |
| 11 | Software adoption | [Jobber](https://getjobber.com), [Housecall Pro](https://www.housecallpro.com), plus fence estimating tools; many firms still use spreadsheets and paper. Estimated FSM penetration ≈30–40%. | same | [ESTIMATE: no penetration survey found] |
| 12 | AI receptionist competitors, prices | Jobber Receptionist: $29/mo add-on (30 conversations, then $0.79 each); one source says $99; included on Plus. Housecall Pro CSR AI: price on request. Generic AI receptionists from $97.50/mo for 30 calls. | same, in USD | [usecarly review of Jobber AI Receptionist](https://www.usecarly.com/blog/jobber-ai-receptionist/) · [Jobber vs Housecall Pro](https://theaicareerlab.com/blog/jobber-vs-housecall-pro) · [Jobber blog](https://www.getjobber.com/?p=41276) |
| 13 | Seasonality | Apr–Sep; Sun Belt runs year-round | May–Oct; ground freeze stops most installs Dec–Mar | [ESTIMATE: construction season] |
| 14 | Barriers to selling AI | Low. TCPA consent applies to SMS text-back; call-recording consent is required in two-party states. | CASL applies to SMS and email; Quebec Law 25 and French-language rules | [FCC TCPA](https://www.fcc.gov/general/telemarketing-and-robocalls) · [CRTC CASL](https://crtc.gc.ca/eng/internet/anti.htm) |

- **ROI multiple:** SaaS (US$91,032 × 30%) ÷ US$3,120 = **8.8×**. Agency (US$91,032 × 30%) ÷ US$4,680 = **5.8×**.
- **SAM:** (5,090 + 1,283) × C$4,308 = **≈C$27.5M/yr**.
- **Analyst note:** Fence has a high ticket and a phone-heavy, seasonal lead flow that peaks while crews are on site, so a missed call is very costly and the ROI is among the best here. The niche is small and the count is the least reliable in this pack. It works better as a proof-point vertical inside a wider "outdoor/exterior contractors" offer than as a standalone focus.

---

## 2. Painting contractors, residential (NAICS 238320 Painting and wall covering contractors)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | ≈35,000 employer establishments. IBISWorld counts 231k–244k businesses including non-employers. | 13,397 businesses (2024) | US: [First Research via BVR](https://www.bvresources.com/articles/first-research-us-industry-profile/painting-wall-covering-contractors) · [IBISWorld painters](https://www.ibisworld.com/united-states/number-of-businesses/painters/187/) · CA: [ISED Canadian Industry Statistics, 23832](https://ised-isde.canada.ca/app/ixb/cis/performance/23832) |
| 2 | Share with 2–50 employees and serving residential, and count | 65% × 70% residential → **≈15,925** | 45% × 70% → **≈4,220** | [ESTIMATE: CBP pattern for specialty trades, where about half of establishments have 1–4 employees. The residential share is assumed. The ISED count includes very small firms, so a lower share.] |
| 3 | Industry revenue; 2025–30 CAGR | US$49.3bn (2025, −0.1%); earlier edition US$44.0bn → **≈1.5% CAGR** | **≈C$6.8bn** | [IBISWorld painters market size](https://img3.ibisworld.com/united-states/market-size/painters/187) · CAGR [ESTIMATE: flat 2025, repaint demand follows existing-home sales] · CA [ESTIMATE: US × 10% × 1.38] |
| 4 | Average ticket (range) | **US$3,000** (exterior $1,900–$4,500; interior room jobs lower) | **≈C$4,140** | Exterior range: [Angi via search of angi.com cost guides](https://www.angi.com/articles/2026-home-trends-and-costs.htm). Blended figure: [ESTIMATE: mix of interior and exterior jobs; no interior average found] |
| 5 | LTV / repeat share | Repaint cycle 5–10 yrs; repeat and referral customers estimated at ≈30–40% of jobs | same | [ESTIMATE]. Referral leads close at 50%+ ([webtonic benchmarks](https://www.webtonic.io/blog/painting-digital-marketing-statistics)). |
| 6 | Inbound leads per month | **30** | 30 | [ESTIMATE: a $3k/mo Google Ads example produced 17–24 leads ([webtonic](https://www.webtonic.io/blog/painting-digital-marketing-statistics)), plus referrals and GBP; painting CPL ≈$138–174] |
| 7 | Missed-call rate; speed-to-lead | **27%** unanswered (home services) | 27% | [Invoca](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses) · CA [ESTIMATE: same rate] |
| 8 | Lead-to-job close rate | **25%**. Paid leads ≈20%; bid-to-close 30–40%; interior repaints 40–55%. | 25% | [webtonic](https://www.webtonic.io/blog/painting-digital-marketing-statistics) · [1000xsales calculator](https://1000xsales.pages.dev/resources/painting-marketing-budget-calculator). The 25% blend is an [ESTIMATE]. |
| 9 | **Revenue lost per firm per year** | 30 × 12 × 0.27 × 0.25 × $3,000 = **US$72,900** | 30 × 12 × 0.27 × 0.25 × C$4,140 = **C$100,600** | Calculated from #4, #6, #7 and #8 |
| 10 | Marketing spend | 3–10% of revenue; top performers 7–12%; another source says 8–15% | same | [webtonic](https://www.webtonic.io/blog/painting-digital-marketing-statistics) · [1000xsales](https://1000xsales.pages.dev/resources/painting-marketing-budget-calculator) (both vendors) |
| 11 | Software adoption | [Jobber](https://getjobber.com), [Housecall Pro](https://www.housecallpro.com), [PaintScout](https://www.paintscout.com), [DripJobs](https://www.dripjobs.com). Estimated FSM/CRM penetration ≈35–45%. | same | [ESTIMATE: no penetration survey found] |
| 12 | AI receptionist competitors, prices | Jobber Receptionist $29–99/mo; Housecall Pro CSR AI on request; generic AI receptionists from $97.50/mo | same, in USD | As for fence, #12 |
| 13 | Seasonality | Exterior Apr–Oct; interior work fills winter | Exterior May–Sep; stronger winter interior dip | [ESTIMATE] |
| 14 | Barriers to selling AI | Low; TCPA, recording consent | CASL; Quebec Law 25 | As for fence, #14 |

- **ROI multiple:** SaaS (US$72,900 × 30%) ÷ US$3,120 = **7.0×**. Agency (US$72,900 × 30%) ÷ US$4,680 = **4.7×**.
- **SAM:** (15,925 + 4,220) × C$4,308 = **≈C$86.8M/yr**.
- **Analyst note:** Painting has a mid-size reachable base, owner-operators who estimate on site and miss calls, and an existing reference client. The main risk is the low barrier to entry and high churn of small painters, which shortens customer lifetime for a subscription. Sell on the 12-month agency plan rather than month-to-month SaaS.

---

## 3. Event planning / event planners (IBISWorld "Party & Event Planners" OD-4414 ≈ NAICS 812990 part; Canada uses NAICS 561920 Convention and trade show organizers)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | 3,449 businesses (2025, +5.5%; average 2.9 employees). One IBISWorld page says 114k, which likely includes solo and freelance planners. | 1,213 businesses (2025; trade show and event planning, so it includes trade-show organizers) | [IBISWorld party & event planners](https://ibisworld.com/industry-statistics/number-of-businesses/party-event-planners-united-states) · [IBISWorld Canada trade show & event planning](https://www.ibisworld.com/canada/number-of-businesses/trade-show-event-planning/1502) |
| 2 | Share with 2–50 employees, and count | 60% → **≈2,069** | 60% → **≈728** | [ESTIMATE: average firm size of 2.9 implies many 1–3 person firms] |
| 3 | Industry revenue; 2025–30 CAGR | US$1.7bn (2025); 2020–25 CAGR 1.9% → **≈2.5%** 2025–30 | C$2.9bn (2025; includes trade shows); 2020–25 CAGR −0.5% → **≈1%** | [IBISWorld US market size](https://www.ibisworld.com/united-states/market-size/party-event-planners/4414/) · [IBISWorld CA market size](https://img3.ibisworld.com/canada/market-size/trade-show-event-planning/1502) · forward CAGR [ESTIMATE] |
| 4 | Average ticket (range) | **US$3,000** blended. Wedding planner average $2,100 (day-of $1,400; full service $4,100); Zola average $4,047 ($3,200–4,900). Hourly rates $75–275. | **≈C$4,140** | [The Knot 2025 Real Weddings Study](https://www.theknot.com/content/how-much-do-wedding-planners-charge) · [Zola](https://www.zola.com/expert-advice/how-much-do-wedding-coordinators-cost) · blend [ESTIMATE] |
| 5 | LTV / repeat share | Weddings are one-off. Corporate and social clients repeat yearly. Repeat share estimated at ≈20–30%. | same | [ESTIMATE] |
| 6 | Inbound leads per month (web form, Instagram DM, email, marketplace; phone is a minority) | **20** inquiries | 20 | [ESTIMATE: small planner; inquiry volume peaks Jan–Mar after engagement season] |
| 7 | Unanswered or slow-inquiry rate; speed-to-lead | **30%** lost to no or slow reply. On the Eventective marketplace, vendors respond to 62% of planner inquiries (38% unanswered). 86% of clients book the first business to reply. Contacting within 5 min is 21× better than at 30 min. | 30% | [Eventective](https://www.eventective.com/pros/resources/articles/how-to-meet-the-need-for-speed) · [HoneyBook](https://www.honeybook.com/blog/customer-responsiveness) · [iVvy](https://www.ivvy.com/blog/5-ways-slow-responses-hurt-your-venue/) (vendor claims). The 30% is an [ESTIMATE] below the marketplace's 38%. |
| 8 | Inquiry-to-booking close rate | **20%** | 20% | [ESTIMATE: many inquiries are price-shoppers] |
| 9 | **Revenue lost per firm per year** | 20 × 12 × 0.30 × 0.20 × $3,000 = **US$43,200** | 20 × 12 × 0.30 × 0.20 × C$4,140 = **C$59,600** | Calculated from #4, #6, #7 and #8 |
| 10 | Marketing spend | 5–10% of revenue (Instagram, The Knot/WeddingWire listings) | same | [ESTIMATE] |
| 11 | Software adoption | [HoneyBook](https://www.honeybook.com/business-type/events), [Dubsado](https://www.dubsado.com), Aisle Planner. Venues use [Tripleseat](https://tripleseat.com) or Perfect Venue. Estimated client-flow CRM penetration ≈50%+, higher than in the trades. | same | [ESTIMATE] |
| 12 | AI lead-response competitors, prices | HoneyBook AI (priority lead alerts, AI drafting) is bundled in plans; it claims 30% higher booking rate and 20% faster response. Venue tools such as iVvy and Tripleseat offer automated inquiry replies. | same | [HoneyBook AI features](https://www.honeybook.com/blog/honeybook-ai-features). Prices not verified. |
| 13 | Seasonality | Weddings May–Oct; corporate holiday Nov–Dec; inquiry peak Jan–Mar | same, with a shorter outdoor season | [ESTIMATE] |
| 14 | Barriers to selling AI | Low. Brand voice and taste matter, so planners distrust generic bots. Instagram DM automation depends on Meta API rules. | CASL; Law 25 | [ESTIMATE] / [CRTC CASL](https://crtc.gc.ca/eng/internet/anti.htm) |

- **Venues (separately):** no venue business count or ticket could be sourced within the search budget. Venues sit under NAICS 531120 (lessors of non-residential buildings) and 7224/7225 (bars and restaurants with private rooms), so a clean count needs CBP access. Lead-response evidence is stronger for venues than for planners (Eventective, iVvy) and booking values are higher. They deserve their own row in a later pass.
- **ROI multiple:** SaaS (US$43,200 × 30%) ÷ US$3,120 = **4.2×**. Agency (US$43,200 × 30%) ÷ US$4,680 = **2.8×**.
- **SAM:** (2,069 + 728) × C$4,308 = **≈C$12.0M/yr**.
- **Analyst note:** Event planning is the weakest focus candidate. The firm base is tiny and fragmented, tickets are lower, HoneyBook already owns the planner workflow with bundled AI, and Velogics' voice receptionist matters less because leads come through text channels. Keep it as a referenceable client. Look at venues instead, which have higher booking values and are already a listed Velogics industry.

---

## 4. Landscaping and snow removal (NAICS 561730 Landscaping services; snow plowing for residential and commercial lots sits here or in 561790)

| # | Metric | US | Canada | Source / method |
|---|--------|----|--------|-----------------|
| 1 | Number of businesses | 117,969 employer establishments (2023). IBISWorld counts 692,777 including non-employers. | 17,931 businesses (2025, IBISWorld); StatCan/ISED lists ≈19,115 | US: [startbusinessbystate citing Census](https://startbusinessbystate.com/landscaping-industry-statistics/) · [IBISWorld](https://www.ibisworld.com/united-states/number-of-businesses/landscaping-services/1497/) · CA: [IBISWorld Canada](https://www.ibisworld.com/canada/number-of-businesses/landscaping-services/1497/) · [ISED 56173](https://ised-isde.canada.ca/app/ixb/cis/performance/56173) |
| 2 | Share with 2–50 employees, and count | 65% → **≈76,680** | 55% → **≈9,862** | [ESTIMATE: CBP size pattern for 561730, many 1–4 employee crews] |
| 3 | Industry revenue; 2025–30 CAGR | US$188.8bn (2025, +5.8%); Mordor ≈US$186bn → **≈3% CAGR** | C$14.6bn (2025) → **≈2.5%** | [IBISWorld market size](https://www.ibisworld.com/united-states/market-size/landscaping-services/1497/) · [Mordor](https://www.mordorintelligence.com/industry-reports/united-states-landscaping-market/market-size) · [IBISWorld Canada](https://script.ibisworld.com/canada/market-size/landscaping-services/1497) · CAGR [ESTIMATE] |
| 4 | Average ticket / first-year customer value | **US$2,000** blended first-year value. Mowing $123/visit ($49–203); lawn care $100–200/mo; landscaping project ≈$3,500 ($200–14,000); snow contract $200–600/season. | **≈C$2,760** | [Angi mowing](https://www.angi.com/articles/whats-average-price-mow-lawn.htm) · [Angi lawn care](https://angi.com/articles/lawn-care-cost.htm) · [HomeGuide snow](https://homeguide.com/costs/lawn-care-prices) · blend [ESTIMATE: 60% maintenance at ≈$1,000/season + 40% projects at ≈$3,500] |
| 5 | LTV / repeat share | High. Maintenance and snow contracts recur yearly. Recurring revenue estimated at ≈60–70% for maintenance-led firms. Multi-year LTV ≈$3–5k per residential account. | same; snow adds winter revenue that US southern firms lack | [ESTIMATE] |
| 6 | Inbound leads per month | **45** (spring peak 80+; first snowfall spike in Canada) | 45 | [ESTIMATE: larger customer base, many low-value requests] |
| 7 | Missed-call rate; speed-to-lead | **27%** unanswered (home services); crews are in the field and noise makes calls hard to answer | 27% | [Invoca](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses) · CA [ESTIMATE: same rate] |
| 8 | Lead-to-job close rate | **30%** | 30% | [ESTIMATE: smaller-ticket recurring services close faster than projects] |
| 9 | **Revenue lost per firm per year** | 45 × 12 × 0.27 × 0.30 × $2,000 = **US$87,500** | 45 × 12 × 0.27 × 0.30 × C$2,760 = **C$120,700** | Calculated from #4, #6, #7 and #8 |
| 10 | Marketing spend | 2–5% of revenue (route density and referrals matter more than ads) | same | [ESTIMATE] |
| 11 | Software adoption | [Jobber](https://getjobber.com) (strong in lawn care), [Aspire](https://www.youraspire.com), [LMN](https://golmn.com), Service Autopilot, [Housecall Pro](https://www.housecallpro.com). Estimated penetration ≈40–50%, the highest of the four. | same; Jobber is Canadian (Edmonton) and strong here | [ESTIMATE] |
| 12 | AI receptionist competitors, prices | Jobber Receptionist $29–99/mo, sold into an installed base. Housecall Pro CSR AI on request. Generic AI receptionists from $97.50/mo. | same, in USD | As for fence, #12 |
| 13 | Seasonality | Mar–Nov; snow Nov–Mar in northern states | Apr–Oct landscaping; Nov–Mar snow (contracts sold Aug–Oct) | [ESTIMATE] |
| 14 | Barriers to selling AI | Low. Spanish-language calls are common in US crews' markets (the AI needs to be bilingual). | French in Quebec (Bill 96, Law 25); CASL | [ESTIMATE] / [CRTC CASL](https://crtc.gc.ca/eng/internet/anti.htm) |

- **ROI multiple:** SaaS (US$87,480 × 30%) ÷ US$3,120 = **8.4×**. Agency (US$87,480 × 30%) ÷ US$4,680 = **5.6×**.
- **SAM:** (76,680 + 9,862) × C$4,308 = **≈C$372.8M/yr**.
- **Analyst note:** Landscaping and snow removal is by far the largest reachable base, and its ROI is close to fence's. The loyalty and win-back product fits its recurring contracts, and snow gives Canadian firms a second inbound peak, which suits an Ottawa-based seller. The main risk is Jobber, which is Canadian, dominant in lawn care, and already sells an AI receptionist to its base at $29–99/mo. Velogics would need to sell alongside Jobber (SEO plus AI front office) rather than replace it.

---

## Cross-industry summary

| Industry | US+CA firms (2–50 emp.) | Avg ticket (US) | Lost / firm / yr (US) | ROI SaaS / agency | SAM (C$/yr) |
|---|---|---|---|---|---|
| Fence | 6,373 | $3,211 | $91,000 | 8.8× / 5.8× | C$27.5M |
| Painting (residential) | 20,145 | $3,000 | $72,900 | 7.0× / 4.7× | C$86.8M |
| Event planners | 2,797 | $3,000 | $43,200 | 4.2× / 2.8× | C$12.0M |
| Landscaping + snow | 86,542 | $2,000 | $87,500 | 8.4× / 5.6× | C$372.8M |

**Figure provenance:** about 42 sourced figures (with links) and 48 [ESTIMATE] figures. The calculated rows (#9, ROI, SAM) are counted as estimates because they depend on estimated inputs. The least reliable inputs are #2 (size shares), #6 (leads per month) and #8 (close rates). The most useful next step is to allow api.census.gov and ised-isde.canada.ca so #2 can use exact CBP and ISED size-band counts.
