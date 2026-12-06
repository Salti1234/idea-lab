# Velogics market study: which industry to specialise in (16 industries, normalised)

_Venture: velogics · Prepared by the market-competition specialist as a management-consulting study · 2026-12-06_
_Inputs: the four data packs in this folder (`group-1` to `group-4`), `SCHEMA.md`, `03-market.md`, `05-gtm.md`, `06-critique.md`, and the Velogics venture profile. Model: one Python script applied identically to all 16 industries. Currency: CAD unless marked (US$1 = C$1.38)._

## 1. Executive summary

**Recommendation: make owner-run residential remodelling firms (kitchen, bath and basement renovators with 2–20 staff; Canada first, then the US) Velogics' focus industry, with HVAC as the alternative.** Remodelling scores **63/100**, against 53 for HVAC and 50 for restoration. It has the largest serviceable market: **116,000 small firms and a C$501M SAM**, 3.1× HVAC's fit-adjusted C$160M. It has the highest recoverable value per firm: **C$41k a year, or 6.4× the C$6,444 agency bundle** (9.5× SaaS). And it faces moderate competition (3/5), while HVAC is the most contested market of the 16 (5/5, with Jobber selling AI voice at US$29/mo). Remodelling stays #1 in all four requested stress tests: callback factor of 30% and 70%, leads halved, and proof weight doubled.

**Main risk:** the lead assumes a missed call costs a planned-project contractor as much as an emergency trade. If only 30% of missed remodelling leads are truly lost, against 70% for HVAC, HVAC moves to #1 (58.7 vs 56.3). Velogics' proof is also thinner in remodelling (3/5) than in HVAC (5/5). About half of all inputs are modelled rather than measured.

## 2. Methodology and baseline assumptions

**One model for all 16 industries.** Lost revenue per firm per year = leads/month × 12 × missed-or-slow rate × close rate × ticket × callback factor. Recoverable revenue = lost × 30%. ROI = recoverable ÷ annual price. Firm counts, leads/month, close rates and tickets come from each pack; the normalised parameters below replace the packs' inconsistent ones.

| Parameter | Value used | Why |
|---|---|---|
| Missed/slow-lead rate, phone-led trades | **22%** | Midpoint of CallRail 14% and Invoca 27%. The packs used 20% (group 1), 27% (groups 2–3) and 15–20% (group 4). Plumbing's 26% Invoca segment figure is secondhand, so it was not used. |
| Industry-specific rates | Real estate **40%**; event planning **30%**; mortgage brokers **30%** | Sourced non-phone lead channels: real-estate secret-shopper audits (40–47% no reply); Eventective 38% unanswered (30% used); lender speed-to-lead studies. |
| Callback factor | **50%** of missed leads are truly lost | The schema formula assumed 100%; group 2 estimated 30–60%. Tested at 30% and 70%. |
| Recoverable share | **30%** | Schema default. |
| Prices | SaaS **C$4,308/yr**; agency **C$6,444/yr** | Velogics bundle and SEO + voice bundle. |
| FX; Canadian inputs | 1.38; CA ticket = US × 1.38 unless the pack gave Canadian values (real estate, towing, trucking, mortgage) | Lost revenue is the firm-weighted US+CA average in CAD. |
| Ticket caps (*) | Remodelling **US$15,000** (pack: $20k median project); roofing **US$3,269** (25% replacement / 75% repair; pack 40/60 = $4,538); restoration **US$3,503** (water + mould only; fire jobs are mostly insurer-routed; pack $5,868); generators **US$3,880** (30% installs; pack 40% = $5,000) | Typical inbound job rather than project medians. The remodelling cap uses Houzz's 2026 planned median ($15k), between Hatch's $12k average job and Houzz's $20k completed median. |
| SAM | Headline = all 2–50-employee firms × C$4,308. **Fit-adjusted** (used in scoring) = firms whose demand arrives as inbound leads: HVAC and plumbing 70% residential; electrical 45% residential; real estate 40% (lead-buying teams); trucking 67,500 (direct-shipper carriers + small brokers, per pack). | Avoids rewarding headcount that Velogics cannot sell to. |
| Composite score | ROI 25% (agency ROI, linear 1×→10×, capped) · SAM 20% (log scale, C$10M = 0 to C$500M = 1) · competitive intensity, inverse 20% · sales accessibility 15% · Velogics proof 10% · evidence 10% (A = 1.0, B = 0.6, C = 0.2) | Agency ROI is used because it is the harder test. ROI is capped at 10× because a buyer does not value 20× more than 10× and the inputs are modelled. |

**Rubrics.** *Competitive intensity* (5 = most intense): count and price of vertical AI tools and FSM/CRM-native AI (Jobber US$29/mo, Roofr US$99, Ylopo/Structurely, HoneyBook). *Sales accessibility* (5 = easiest): association and channel density (supply houses, dealer networks, the FUB directory, public registries) and owner reachability. *Velogics proof*: 5 = paying client + public quantified result; 4 = paying client or quantified case study; 3 = review, portfolio or listed client; 2 = listed industry, no client; 1 = none. *Evidence grade*: points for a sourced firm count, ticket, close rate, vertical-specific miss rate, lead volume and size split (A ≥ 4 of 6, B 2.5–3.5, C < 2.5).

**Sanity check: inputs and implied inbound-lead revenue per firm (US).** By construction, lost revenue ≈ inbound-lead revenue × miss rate × callback factor, so the packs' lead-volume assumptions drive the ranking as much as the tickets do. NAHB's 2025 member census puts median remodeler revenue at **US$2.1M with 5 payroll staff** ([NAHB](https://www.nahb.org/blog/2026/09/residential-remodelers-nahb-census-data)), so the US$900k implied for remodelling is plausible. NAHB's median of 8–12 jobs over $10k a year, though, suggests fewer and larger jobs than 25 leads/month implies.

| Industry | Leads/mo (US, pack) | Missed/slow rate | Close rate | Ticket US$ | Implied inbound-lead revenue/firm (sanity check) |
|---|---|---|---|---|---|
| Remodelling | 25 | 22% | 20% | 15,000* | US$900k |
| HVAC | 100 | 22% | 38% | 1,600 | US$730k |
| Restoration | 30 | 22% | 50% | 3,503* | US$630k |
| Real-estate teams | 50 | 40% | 3% | 12,000 GCI | US$216k |
| Standby generators | 40 | 22% | 35% | 3,880* | US$652k |
| Plumbing | 100 | 22% | 43% | 650 | US$335k |
| Painting | 30 | 22% | 25% | 3,000 | US$270k |
| Landscaping + snow | 45 | 22% | 30% | 2,000 | US$324k |
| Electrical | 80 | 22% | 41% | 600 | US$236k |
| Roofing | 60 | 22% | 25% | 3,269* | US$588k |
| Trucking (carriers + brokers) | 40 | 22% | 25% | 1,300/load | US$156k |
| Fence | 35 | 22% | 25% | 3,211 | US$337k |
| Garage doors | 100 | 22% | 60% | 503 | US$362k |
| Towing | 120 | 22% | 50% | 150 | US$108k |
| Mortgage brokers | 40 | 30% | 8% | 8,000 comp | US$307k |
| Event planning | 20 | 30% | 20% | 3,000 | US$144k |
**Honest caveats.** About half of all figures in the packs are modelled (group 1: 67 citations vs 73 estimates; group 3: 42 vs 48; group 4: 42 vs ~60). Census CBP/SUSB, ISED and StatCan primary tables **could not be reached** from the research sessions, so the 2–50-employee shares are estimates applied to IBISWorld or Census totals. Leads/month and most close rates are estimates in every industry. Treat absolute dollars as order-of-magnitude. The *relative* ranking is more robust because the same method is applied to all 16.

## 3. Industry comparison (all 16)

| Rank | Industry | Small firms US+CA (2–50) | Fit-adjusted firms | Avg ticket US$ | Lost rev/firm/yr (normalised) | Recoverable/firm/yr | ROI× SaaS / agency | SAM headline | SAM fit-adj. | Competition (5=intense) | Access (5=easy) | Proof (5=strong) | Evidence | Composite /100 | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Remodelling | 116,263 | 116,263 | 15,000* | C$136.6k | C$41.0k | 9.5× / 6.4× | C$500.9M | C$500.9M | 3 | 3 | 3 | B | **63.4** | Focus |
| 2 | HVAC | 52,991 | 37,094 | 1,600 | C$110.8k | C$33.2k | 7.7× / 5.2× | C$228.3M | C$159.8M | 5 | 4 | 5 | B | **53.0** | Strong alternative |
| 3 | Restoration | 19,678 | 19,678 | 3,503* | C$95.7k | C$28.7k | 6.7× / 4.5× | C$84.8M | C$84.8M | 2 | 3 | 3 | C | **50.0** | Strong alternative (data-gated) |
| 4 | Real-estate teams | 64,420 | 25,768 | 12,000 GCI | C$56.4k | C$16.9k | 3.9× / 2.6× | C$277.5M | C$111.0M | 4.5 | 5 | 4 | B | **47.8** | Secondary (low-capacity fallback) |
| 5 | Standby generators | 9,000 | 9,000 | 3,880* | C$98.9k | C$29.7k | 6.9× / 4.6× | C$38.8M | C$38.8M | 3 | 4 | 2 | C | **42.7** | Secondary (HVAC sub-niche) |
| 6 | Plumbing | 56,929 | 39,850 | 650 | C$50.9k | C$15.3k | 3.5× / 2.4× | C$245.3M | C$171.7M | 5 | 4 | 2 | A | **42.1** | Secondary |
| 7 | Painting | 20,145 | 20,145 | 3,000 | C$41.0k | C$12.3k | 2.9× / 1.9× | C$86.8M | C$86.8M | 3.5 | 3 | 4 | B | **42.1** | Secondary (keep client; fold into remodelling offer) |
| 8 | Landscaping + snow | 86,542 | 86,542 | 2,000 | C$49.2k | C$14.8k | 3.4× / 2.3× | C$372.8M | C$372.8M | 4.5 | 4 | 2 | C | **40.3** | Secondary |
| 9 | Electrical | 111,912 | 50,360 | 600 | C$35.8k | C$10.8k | 2.5× / 1.7× | C$482.1M | C$217.0M | 4 | 3 | 2 | B | **38.6** | Avoid as focus |
| 10 | Roofing | 16,496 | 16,496 | 3,269* | C$89.3k | C$26.8k | 6.2× / 4.2× | C$71.1M | C$71.1M | 4 | 3 | 1 | B | **37.3** | Secondary |
| 11 | Trucking (carriers + brokers) | 220,600 | 67,500 | 1,300/load | C$23.3k | C$7.0k | 1.6× / 1.1× | C$950.3M | C$290.8M | 3 | 2 | 1 | B | **37.2** | Avoid |
| 12 | Fence | 6,373 | 6,373 | 3,211 | C$51.2k | C$15.4k | 3.6× / 2.4× | C$27.5M | C$27.5M | 3 | 3 | 4 | C | **36.0** | Secondary (keep client; fold into remodelling offer) |
| 13 | Garage doors | 8,984 | 8,984 | 503 | C$55.0k | C$16.5k | 3.8× / 2.6× | C$38.7M | C$38.7M | 3 | 3 | 3 | C | **35.8** | Secondary |
| 14 | Towing | 18,830 | 18,830 | 150 | C$16.1k | C$4.8k | 1.1× / 0.8× | C$81.1M | C$81.1M | 2 | 2 | 1 | B | **35.5** | Avoid |
| 15 | Mortgage brokers | 9,060 | 9,060 | 8,000 comp | C$56.6k | C$17.0k | 3.9× / 2.6× | C$39.0M | C$39.0M | 3.5 | 3 | 1 | C | **28.5** | Avoid (cross-sell only) |
| 16 | Event planning | 2,797 | 2,797 | 3,000 | C$29.8k | C$8.9k | 2.1× / 1.4× | C$12.0M | C$12.0M | 4 | 2 | 4 | B | **24.3** | Avoid (keep client, do not pursue) |
\* Ticket capped to the typical inbound job (see section 2). Lost and recoverable revenue are per firm per year in CAD, firm-weighted across the US and Canada. ROI multiples use recoverable revenue ÷ C$4,308 (SaaS) and ÷ C$6,444 (agency). Competition: 5 = most intense. Access and proof: 5 = best.

**Where the points come from (top 5).** Remodelling's 10.4-point lead over HVAC comes from SAM (+5.8) and competition (+10.0). HVAC wins back points on access (+3.7) and proof (+5.0).

| Industry | ROI (25) | SAM (20) | Competition inv. (20) | Access (15) | Proof (10) | Evidence (10) | Total |
|---|---|---|---|---|---|---|---|
| Remodelling | 14.9 | 20.0 | 10.0 | 7.5 | 5.0 | 6.0 | 63.4 |
| HVAC | 11.5 | 14.2 | 0.0 | 11.2 | 10.0 | 6.0 | 53.0 |
| Restoration | 9.6 | 10.9 | 15.0 | 7.5 | 5.0 | 2.0 | 50.0 |
| Real-estate teams | 4.5 | 12.3 | 2.5 | 15.0 | 7.5 | 6.0 | 47.8 |
| Standby generators | 10.0 | 6.9 | 10.0 | 11.2 | 2.5 | 2.0 | 42.7 |
**Comparison with the packs.** Normalisation cuts every ROI by roughly half (miss rate 22% instead of 20–27%, and only half of missed leads truly lost). HVAC goes from 14.0× to 7.7× SaaS, remodelling from 31.2× to 9.5×, roofing from 21.2× to 6.2×, and towing from 1.6× to 1.1×. The order among the trades barely changes. Real estate drops (8.3× → 3.9×) once Canadian teams (30 leads/month) and the callback factor are included.

**Realistic SOM (ARR at C$4,308/yr, share of fit-adjusted firms).**

| Industry | 0.5% share (ARR) | 1% share (ARR) | 2% share (ARR) |
|---|---|---|---|
| Remodelling | 581 firms → C$2.5M | 1,163 firms → C$5.0M | 2,325 firms → C$10.0M |
| HVAC | 185 firms → C$0.8M | 371 firms → C$1.6M | 742 firms → C$3.2M |
| Restoration | 98 firms → C$0.4M | 197 firms → C$0.8M | 394 firms → C$1.7M |
| Real-estate teams | 129 firms → C$0.6M | 258 firms → C$1.1M | 515 firms → C$2.2M |
| Standby generators | 45 firms → C$0.2M | 90 firms → C$0.4M | 180 firms → C$0.8M |
| Plumbing | 199 firms → C$0.9M | 399 firms → C$1.7M | 797 firms → C$3.4M |
| Painting | 101 firms → C$0.4M | 201 firms → C$0.9M | 403 firms → C$1.7M |
| Landscaping + snow | 433 firms → C$1.9M | 865 firms → C$3.7M | 1,731 firms → C$7.5M |
| Electrical | 252 firms → C$1.1M | 504 firms → C$2.2M | 1,007 firms → C$4.3M |
| Roofing | 82 firms → C$0.4M | 165 firms → C$0.7M | 330 firms → C$1.4M |
| Trucking (carriers + brokers) | 338 firms → C$1.5M | 675 firms → C$2.9M | 1,350 firms → C$5.8M |
| Fence | 32 firms → C$0.1M | 64 firms → C$0.3M | 127 firms → C$0.5M |
| Garage doors | 45 firms → C$0.2M | 90 firms → C$0.4M | 180 firms → C$0.8M |
| Towing | 94 firms → C$0.4M | 188 firms → C$0.8M | 377 firms → C$1.6M |
| Mortgage brokers | 45 firms → C$0.2M | 91 firms → C$0.4M | 181 firms → C$0.8M |
| Event planning | 14 firms → C$0.1M | 28 firms → C$0.1M | 56 firms → C$0.2M |
**What SOM really is for Velogics.** At 15 founder hours a week, `05-gtm.md` models 22–37 clients by month 24, i.e. **~C$0.1–0.2M ARR**. That is 0.03% of remodelling's fit-adjusted firms and 0.1% of HVAC's. Every candidate except event planning and fence offers more market than one seller can serve. So market size matters mainly as **message density** (more lookalike prospects per city, more referrals, more reusable SEO templates), not as a ceiling.

## 4. Industry profiles

**1. Residential remodelling (NAICS 236118) · 63.4 · Focus**
- Market: US owner improvement spending US$524B (JCHS LIRA), growing only ~0.5–1.6% to 2027; Canada ~C$85B (estimate). 97,743 US + 18,520 CA small firms.
- Economics: US$15k typical job, 25 leads/month, 20% close; lost **C$136.6k**/firm/yr, recoverable **C$41.0k** → **9.5× SaaS / 6.4× agency**, the best of the 16.
- Competition (3/5): generic AI receptionists (Phone2 US$89, Upfirst US$25–60, Smith.ai US$300+) and Buildertrend/Houzz Pro, which focus on proposals and CRM rather than answering. No US$29 voice add-on is bundled into the tool remodelers already use.
- Fit: the value is speed-to-estimate, follow-up and local SEO, which match Velogics' Front Desk (quotes, booking, CRM) plus the agency site/SEO plan. Velogics has a listed "renovation & contractors" offer and portfolio work (decks); proof 3/5.
- Verdict: **Focus.** Risk: big-ticket buyers leave voicemails and compare bids, so the callback factor may be lower than in emergency trades (see section 5).

**2. HVAC, residential (NAICS 238220 part) · 53.0 · Strong alternative**
- Market: US ~US$138B (estimate), Canada C$17.3B, ~3% CAGR; 52,991 small firms, ~37,100 residential.
- Economics: US$1,600 blended ticket, 100 calls/month, 38% booking (ServiceTitan); lost **C$110.8k**, recoverable **C$33.2k** → **7.7× / 5.2×**. Two peak seasons plus heat-pump rebates.
- Competition (5/5, the most intense): Jobber AI Receptionist US$29/mo (unlimited on Plus), HCP CSR AI, ServiceTitan, Avoca US$1–3.5k, Sameday US$449–789, plus agencies such as Scorpion.
- Fit: the strongest Velogics proof of all 16 (current agency client plus "180+ tune-ups won back", which has no baseline); good channels (HRAI, ACCA, supply houses).
- Verdict: **Strong alternative**, and #1 if emergency-trade callbacks are worse than planned-project callbacks. Win on the bundle (site + SEO + win-back), not on voice.

**3. Restoration: water, fire, mould · 50.0 · Strong alternative (data-gated)**
- Market: US$7.2B narrow IBISWorld definition, 2–3% CAGR, catastrophe-driven; ~19,700 small firms (soft count, no single NAICS code).
- Economics: US$3,503 water/mould ticket, 30 leads/month, 50% close (estimate); lost **C$95.7k**, recoverable **C$28.7k** → **6.7× / 4.5×**.
- Competition (2/5): **no restoration-specific AI receptionist with public pricing found**; mostly 24/7 human answering services. Google LSAs and lead sellers capture much of the intent.
- Fit: 24/7 emergency calls that go to the first firm that answers suit the voice receptionist; Velogics has a restoration review and portfolio client (proof 3/5).
- Verdict: **Strong alternative, data-gated.** Evidence grade C (count, leads and close rate all estimated); insurer/TPA programmes bypass the phone.

**4. Real-estate teams and small brokerages · 47.8 · Secondary (low-capacity fallback)**
- Market: US ~US$84B GCI, Canada ~C$12.8B; Canadian 2026 sales −5.2%, rebound in 2027. ~64,400 teams and small brokerages, ~25,800 lead-buying.
- Economics: US$12k GCI per side, 50 leads/month (US) or 30 (CA), 3% close, **40% no-reply (best-documented pain of all 16)**; lost **C$56.4k**, recoverable **C$16.9k** → **3.9× / 2.6×**.
- Competition (4.5/5): Ylopo, Structurely US$499–999 + setup, Lofty, BoldTrail; Follow Up Boss's own AI does not answer leads, which leaves a gap.
- Fit: easiest market to reach (5/5: public agent lists, the FUB integrations directory, remote sale); quantified case study (10-second replies, 12% booked). 66% gross margin, SaaS-shaped (`05-gtm`).
- Verdict: **Secondary.** It rises to #2–3 when leads are halved or proof is double-weighted. It is the best choice **if founder capacity stays under ~20 h/week with no SEO contractor** (05-gtm tie rule).

**5. Standby generator dealers · 42.7 · Secondary (HVAC sub-niche)**
- Market: US home standby gensets US$3.3B, **7.9% CAGR** (fastest of the 16); ~9,000 small dealers (Generac ~9,400), overlapping with HVAC and electrical.
- Economics: US$3,880 blended (30% US$12k installs), 40 calls/month, 35% close; lost **C$98.9k**, recoverable **C$29.7k** → **6.9× / 4.6×**.
- Competition (3/5): no generator-specific AI found; generic tools. Generac's dealer tiers control co-marketing and leads.
- Fit: a dense, listable dealer network (access 4/5); outage-driven call spikes; maintenance plans suit the Loyalty Manager. No Velogics client (proof 2/5).
- Verdict: **Secondary.** SAM is only C$38.8M, so it works as a beachhead *inside* HVAC, not as a standalone vertical.

**6. Plumbing · 42.1 · Secondary**
- Market: US US$170–191B, Canada C$22.4B, ~2–3% CAGR; 56,929 small firms (~39,900 residential).
- Economics: US$650 blended ticket, 100 calls/month, 43% booking (highest); lost **C$50.9k**, recoverable **C$15.3k** → **3.5× / 2.4×**.
- Competition (5/5): Rosie, Trillet and Marlie at US$49, Solvea ~US$30, Jobber US$29, ServiceTitan's AI agent.
- Fit: the most phone-first trade (the only A evidence grade), but tickets are ~60% lower than HVAC's, and Velogics has no client (proof 2/5).
- Verdict: **Secondary.** Sell it as part of an HVAC offer, not as a focus: US$30–49 tools set the price floor.

**7. Painting, residential (NAICS 238320) · 42.1 · Secondary (keep client)**
- Market: US US$49.3B, flat (~1.5% CAGR); ~20,100 small residential firms.
- Economics: US$3,000 ticket, 30 leads/month, 25% close; lost **C$41.0k**, recoverable **C$12.3k** → **2.9× / 1.9×**.
- Competition (3.5/5): Jobber, HCP, PaintScout, DripJobs.
- Fit: current agency client plus review (proof 4/5). The buyer and workflow (on-site estimates, missed calls while on the job) match remodelling's.
- Verdict: **Keep serving; fold into the remodelling/home-improvement offer.** Low barriers to entry mean high small-firm churn.

**8. Landscaping + snow (NAICS 561730) · 40.3 · Secondary**
- Market: US US$188.8B, ~3% CAGR; Canada C$14.6B; ~86,500 small firms, the second-largest SAM (C$373M).
- Economics: US$2,000 first-year value, 45 leads/month, 30% close; lost **C$49.2k**, recoverable **C$14.8k** → **3.4× / 2.3×**. Recurring contracts suit the Loyalty Manager; snow adds a Canadian winter peak.
- Competition (4.5/5): Jobber is Canadian and dominant in lawn care, and sells its AI receptionist into that installed base.
- Fit: a listed Velogics industry with no client (proof 2/5); evidence grade C.
- Verdict: **Secondary.** A large market, but Jobber owns the account.

**9. Electrical (NAICS 238210) · 38.6 · Avoid as focus**
- Market: US US$312–345B (mostly commercial), Canada C$31.7B and shrinking; 111,912 small firms, only ~50,400 residential.
- Economics: US$600 ticket, 80 calls/month, 41% booking; lost **C$35.8k**, recoverable **C$10.8k** → **2.5× / 1.7×**. Advertising is only 0.36% of revenue (IRS), the lowest of the trades.
- Competition (4/5): JustCall, Allo, Rosie, FSM-native AI.
- Fit: proof 2/5; commercial bid work does not arrive as inbound calls.
- Verdict: **Avoid as focus.** Reach residential electrification (panels, EV chargers, generators) through the generator sub-niche instead.

**10. Roofing, residential (NAICS 238160) · 37.3 · Secondary**
- Market: US US$76.4B, ~2.5% CAGR; ~16,500 small residential firms.
- Economics: US$3,269 capped ticket, 60 leads/month, 25% close; lost **C$89.3k**, recoverable **C$26.8k** → **6.2× / 4.2×**, the fourth-best ROI.
- Competition (4/5): Roofr AI US$99, JobNimbus, AccuLynx, ServiceTitan Roofing, plus generic tools.
- Fit: no Velogics proof (1/5); storm-cycle firms come and go, which pushes churn up.
- Verdict: **Secondary.** Good per-firm economics, but no proof, and the incumbent roofing software already bundles AI.

**11. Trucking: small carriers + freight brokers · 37.2 · Avoid**
- Market: ~US$900B freight; 220,600 small firms at face value, ~67,500 that fit (direct-shipper carriers + brokers).
- Economics: US$1,300 per load (gross; a broker keeps ~15%), 40 calls/month; lost **C$23.3k** gross, recoverable **C$7.0k** → **1.6× / 1.1×**, and below 1× on margin.
- Competition (3/5): funded freight-AI players (HappyRobot, Vooma, Parade). Fraud makes owners wary of automation.
- Fit: the home-services bundle (site, SEO, reviews) barely applies; proof 1/5.
- Verdict: **Avoid.** A big headcount with the wrong buying motion.

**12. Fence contractors · 36.0 · Secondary (keep client)**
- Market: US US$20.5B, ~1.5% CAGR; only ~6,400 small firms (the least reliable count).
- Economics: US$3,211 ticket, 35 leads/month, 25% close; lost **C$51.2k**, recoverable **C$15.4k** → **3.6× / 2.4×**.
- Competition (3/5): Jobber and HCP add-ons; many firms still on paper.
- Fit: current agency client (proof 4/5).
- Verdict: **Keep serving; fold into the remodelling/home-improvement offer.** The C$27.5M SAM is too small for a standalone focus.

**13. Garage doors · 35.8 · Secondary**
- Market: ~US$7.0B broad market, ~4% CAGR; ~9,000 small firms (estimate; IBISWorld counts only 299).
- Economics: US$503 ticket, 100 calls/month, 60% close; lost **C$55.0k**, recoverable **C$16.5k** → **3.8× / 2.6×**.
- Competition (3/5): generic tools; private-equity consolidators run central call centres.
- Fit: portfolio client (proof 3/5); evidence grade C.
- Verdict: **Secondary.** Small and price-sensitive; the agency SEO offer is worth more here than the bot.

**14. Towing (NAICS 48841) · 35.5 · Avoid**
- Market: US US$11.3B, ~1% CAGR; ~18,800 small firms.
- Economics: US$150 ticket; lost **C$16.1k**, recoverable **C$4.8k** → **1.1× / 0.8×**, the only industry below break-even on the agency plan.
- Competition (2/5): no vertical AI, but Towbook starts at US$49/mo, and motor clubs route most of the volume.
- Verdict: **Avoid.** The pain is real; the ticket is too small.

**15. Mortgage brokers · 28.5 · Avoid (cross-sell only)**
- Market: US broker channel ~US$7.5B; Canada broker share rising to 38%; ~9,060 small firms.
- Economics: US$8,000 comp per loan (C$5,270 in Canada), 40 leads/month, 8% close; lost **C$56.6k**, recoverable **C$17.0k** → **3.9× / 2.6×**.
- Competition (3.5/5): Conduit, CRM-native AI, and UWM's free AI tools for its brokers. The most regulated of the 16 (only licensed people may discuss rates).
- Verdict: **Avoid as a vertical.** Possible later cross-sell from real-estate teams.

**16. Event planning · 24.3 · Avoid (keep client, do not pursue)**
- Market: US US$1.7B; ~2,800 small firms; **SAM C$12M, the smallest**.
- Economics: US$3,000 ticket, 20 inquiries/month, 30% slow-reply rate (sourced, Eventective 38%); lost **C$29.8k**, recoverable **C$8.9k** → **2.1× / 1.4×**.
- Competition (4/5): HoneyBook owns the planner workflow and bundles AI. Leads come by text channels, so the voice receptionist matters less.
- Fit: current client plus review (proof 4/5), but last or second-to-last in every scenario.
- Verdict: **Keep the client, do not pursue.** Venues (a listed Velogics industry) are worth a separate look.

## 5. Recommendation

**#1 focus: residential remodelling. Sub-niche: owner-run kitchen, bath and basement renovation firms with 2–20 staff that buy leads or rely on Google, Ontario/Canada first, then the US Northeast and Midwest.** The numbers behind it:
- **Largest serviceable market:** 116,263 small firms and a **C$501M SAM**, 3.1× HVAC's fit-adjusted C$160M and 4.5× real estate's C$111M. At 1% share that is 1,163 clients and **C$5.0M ARR**, against C$1.6M for HVAC.
- **Best customer ROI:** **C$41.0k** recoverable per firm per year, **9.5× SaaS / 6.4× agency**, against HVAC's 7.7× / 5.2× and real estate's 3.9× / 2.6×. One recovered US$15k job pays for more than three years of the SaaS bundle.
- **Less contested:** competitive intensity 3/5 against 5/5 for HVAC and plumbing and 4.5/5 for real estate and landscaping. Remodelers' tools (Buildertrend, Houzz Pro) are not bundling a US$29 answering agent.
- **Offer:** lead with the agency bundle (site + local SEO + AI Front Desk with quotes and estimate follow-up; voice optional at +C$149). The pitch is "every estimate request answered and booked the same day," not "24/7 emergency answering." Templated SEO is mandatory to keep gross margin above ~50% (`05-gtm`, `velogics-learnings`).

**#2 alternative: residential HVAC, with standby-generator dealers as its sub-niche.** It is in the top 3 in all 8 scenarios, #2 in 4 of them, and #1 when callback losses are urgency-weighted. It has Velogics' strongest proof (5/5) and good channels (4/5). It is held back by competition: it scores 0 of 20 competition points because Jobber, Housecall Pro and ServiceTitan now bundle AI voice.

**Current-client industries:**
- **Keep serving and use as proof: HVAC, painting, fences.** Painting (#7) and fences (#12) are not focus markets on their own (SAMs of C$87M and C$27.5M; agency ROI 1.9× and 2.4×). Their buyers and workflow, though, match remodelling's, so they become reference clients for a "home-improvement contractors" offer led by remodelling.
- **Keep serving, do not pursue: event planning.** It ranks #15–16 in all 9 scenarios: C$12M SAM, 1.4× agency ROI, and HoneyBook owns the workflow.
- **Real estate:** keep the case study, but do not make it the focus. Its agency ROI (2.6×) is the lowest of the top five, and competition is 4.5/5. **Exception:** if the founder cannot exceed ~20 h/week and has no SEO contractor, the remodelling and HVAC bundles will not scale, and real-estate SaaS (66% gross margin, ~1.5 h/client/month) becomes the pragmatic choice, as in `05-gtm`'s tie rule.

**Sensitivity results.** The four requested tests leave **remodelling #1 in every case**, and **HVAC stays in the top 3 in every case**. The third place rotates between restoration and real estate. The top 3 is identical to the base in 2 of 4 requested tests (callback 30% and 70%). With leads halved or proof double-weighted, real estate replaces restoration at #3, because the ROI cap and log-SAM scale compress the high-ROI trades. I added three stress tests on the one assumption that could flip the answer. With urgency-weighted callbacks (70% truly lost in emergency trades, 30% in planned-project trades), **HVAC takes #1 (58.7 vs 56.3)**. With pack tickets uncapped, remodelling widens its lead (69.3). With urgency weighting and a US$10k remodel ticket together, remodelling falls to #3 (52.8).

| Scenario | Top 3 (composite) | Same top 3 as base? |
|---|---|---|
| Base | Remodelling 63.4, HVAC 53.0, Restoration 50.0 | yes |
| Callback 30% lost | Remodelling 56.3, HVAC 47.2, Restoration 45.1 | yes |
| Callback 70% lost | Remodelling 70.5, HVAC 58.7, Restoration 55.0 | yes |
| Leads halved | Remodelling 54.6, HVAC 45.8, Real-estate teams 44.2 | no |
| Proof weight ×2 | Remodelling 61.9, HVAC 58.2, Real-estate teams 50.8 | no |
| Callback 30% + leads halved | Remodelling 51.0, Real-estate teams 43.3, HVAC 42.9 | no |
| Urgency-weighted callbacks† | HVAC 58.7, Remodelling 56.3, Restoration 55.0 | no |
| Pack tickets uncapped | Remodelling 69.3, Restoration 58.4, HVAC 53.0 | no |
| Urgency + remodel ticket US$10k‡ | HVAC 58.7, Restoration 55.0, Remodelling 52.8 | no |

| Industry | Base | Callback 30% lost | Callback 70% lost | Leads halved | Proof weight ×2 | Callback 30% + leads halved | Urgency-weighted callbacks† | Pack tickets uncapped | Urgency + remodel ticket US$10k‡ |
|---|---|---|---|---|---|---|---|---|---|
| Remodelling | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 3 |
| HVAC | 2 | 2 | 2 | 2 | 2 | 3 | 1 | 3 | 1 |
| Restoration | 3 | 3 | 3 | 4 | 4 | 4 | 3 | 2 | 2 |
| Real-estate teams | 4 | 4 | 4 | 3 | 3 | 2 | 5 | 4 | 5 |
| Standby generators | 5 | 8 | 5 | 10 | 6 | 11 | 4 | 5 | 4 |
| Plumbing | 6 | 6 | 6 | 6 | 8 | 6 | 6 | 6 | 6 |
† Urgency-weighted: 70% of missed leads truly lost for HVAC, plumbing, generators, restoration, garage doors and towing; 50% for electrical, roofing and trucking; 30% for remodelling, painting, fence, landscaping, real estate, mortgage and event planning. ‡ Same, plus a remodelling ticket of US$10,000.

**Reading the sensitivity:** remodelling over HVAC is a **robust result on market size and competition**. It is a **fragile result on per-firm ROI**, because that depends on how many missed remodel enquiries are truly lost. The decision is therefore "remodelling, conditional on measuring that", and section 6 names the data.

## 6. Risks to the recommendation, and the data that would change it

**Risks**
1. **Callback behaviour in planned projects.** If remodel prospects reliably call back or wait for a quote, the missed-lead loss is overstated and HVAC leads (section 5). *Mitigation:* sell speed-to-estimate and follow-up (Front Desk + quotes), which still apply when the first call is not lost.
2. **Thin proof.** Velogics has no current paying remodelling client with measured results (proof 3/5 vs 5/5 for HVAC). The first 3–5 remodelling clients must be instrumented from day one.
3. **Delivery capacity.** The remodelling offer, like HVAC's, is an SEO-heavy agency bundle. Founder-delivered SEO takes gross margin to ~0% (`06-critique`), and growth stalls at 20–30 clients.
4. **Cyclicality.** LIRA forecasts flat remodelling spend through 2027 (+0.5–1.6%), and remodelling is sensitive to rates and home sales. HVAC repair demand is less discretionary.
5. **Data quality.** Remodelling's evidence is grade B: the firm count is sourced (Census, ISED), and the ticket is sourced (Houzz). Leads/month and close rate are estimates, and NAHB's median of 8–12 jobs over $10k a year hints that 25 leads/month may be high for the smallest firms.

**Data that would change the recommendation**
- **Velogics' own client data (highest value, free):** renewal history and churn for the 4 C$388/mo agency clients; booking data for the HVAC client with a baseline (was "180+ tune-ups" incremental?); lead, estimate and close data from any renovation, deck or painting client. If the HVAC client's incremental bookings are measured at ≥3× the remodelling client's, HVAC moves to #1.
- **A measured remodelling callback rate:** the share of missed or slow remodel enquiries that never convert, from 20–30 remodelers' call logs or a mystery-shop of 100 firms. If it is below ~35%, HVAC overtakes remodelling.
- **The 05-gtm head-to-head, with remodelling as an arm:** a booked-discovery-call rate ≥4 points above HVAC's (n = 120 per arm) would confirm the choice. A tie with low founder capacity points to real-estate SaaS.
- **Census CBP/SUSB and ISED size-class tables** for 236118, 238220, 562910 and 531210, to replace the modelled 2–50-employee shares.
- **Founder capacity:** weekly selling and delivery hours, and whether an SEO contractor exists. Under ~20 h/week without a contractor, the answer becomes real-estate SaaS regardless of market attractiveness.

## 7. Sources

Deduplicated from the four data packs (all links as cited there), plus four sources consulted for the remodelling sanity check. `03-market.md`, `05-gtm.md` and `06-critique.md` were used for qualitative context; their links largely duplicate the packs'.

- [1000xsales calculator](https://1000xsales.pages.dev/resources/painting-marketing-budget-calculator)
- [AI Productivity](https://aiproductivity.ai/pricing/structurely/)
- [AI Tools Bakery](https://aitoolsbakery.com/blog/ylopo-pricing-2026/)
- [Allo roundup](https://www.withallo.com/blog/best-ai-phone-answering-services-for-plumbers)
- [Allo, electricians](https://www.withallo.com/blog/best-phone-answering-services-for-electricians)
- [Angi fence installation cost](https://angi.com/articles/how-much-does-fence-installation-cost.htm)
- [Angi fire](https://www.angi.com/articles/how-much-does-fire-damage-restoration-cost.htm)
- [Angi lawn care](https://angi.com/articles/lawn-care-cost.htm)
- [Angi mowing](https://www.angi.com/articles/whats-average-price-mow-lawn.htm)
- [Angi repair](https://www.angi.com/articles/how-much-do-roof-repairs-cost.htm)
- [Angi repair](https://angi.com/articles/most-common-garage-door-repair-costs.htm)
- [Angi replacement](https://angi.com/articles/how-much-does-roof-replacement-cost.htm)
- [Angi via search of angi.com cost guides](https://www.angi.com/articles/2026-home-trends-and-costs.htm)
- [Angi water](https://angi.com/articles/how-much-does-it-cost-repair-water-damage.htm)
- [Aspire](https://www.youraspire.com)
- [Beside](https://beside.com/blog/ai-receptionist-for-roofers)
- [BNN](https://www.bnnbloomberg.ca/business/real-estate/2026/12/03/toronto-home-sales-fall-in-november-but-board-optimistic-buyers-will-return-in-2027/)
- [bntouch.com](https://bntouch.com/?p=17276)
- [Bonney Plumbing case](https://www.servicetitan.com/blog/success-story-bonney-plumbing-contact-center-pro?utm_promo=webinar100)
- [CallRail stats](https://callrail.com/blog/home-services-marketing-statistics)
- [Capterra Relay Tow](https://www.capterra.com/p/10031627/Relay-Tow/)
- [Capterra Towbook pricing](https://www.capterra.com/p/94188/Towbook-Management-Software/pricing/)
- [Carly on Jobber](https://www.usecarly.com/blog/jobber-ai-receptionist/)
- [Conduit](https://conduit.ai/blog/speed-to-lead-for-purchase-vs-refinance-leads-why-your-strategy-should-be-different)
- [ConsumerAffairs](https://www.consumeraffairs.com/homeowners/whole-house-generator-installation-cost.html)
- [Contracting Business](https://www.contractingbusiness.com/contracting-business-success/article/55382815/the-hidden-cost-of-missed-hvac-calls)
- [CP24](https://www.cp24.com/news/canada/2026/10/16/crea-downgrades-home-sales-forecast-for-the-third-time-this-year)
- [CREA annual report](https://annualreport.crea.ca)
- [CRTC CASL](https://crtc.gc.ca/eng/internet/anti.htm)
- [DAT](https://www.dat.com/company/news-events/news-releases/dat-spot-rates-rose-despite-softer-september-volumes)
- [Datawrapper chart](https://datawrapper.dwcdn.net/7Adxc/1/)
- [DripJobs](https://www.dripjobs.com)
- [Dubsado](https://www.dubsado.com)
- [ESTIMATE: 2,355 × ~C$533k average revenue of profitable firms ([ISED financial performance](https://ised-isde.canada.ca/app/ixb/cis/performance/48841)
- [ESTIMATE: climate; storm surges noted in AI-pricing roundups ([Sagnik](https://sagnikbhattacharya.com/blog/plumbers-ai-receptionist-cost-burst-pipe-rules)
- [ESTIMATE: home-services range of 8–12% from [ClicksGeek](https://clicksgeek.com/measurable-marketing-for-roofing/)
- [ESTIMATE: IBISWorld 604,402 HVAC employees ([IBISWorld](https://www.ibisworld.com/industry-statistics/employment/heating-air-conditioning-contractors-united-states/)
- [ESTIMATE: in ISED NAICS 2382 (building-equipment contractors, CA), 34,695 of 64,318 establishments have employees (53.9%) ([ISED 2382](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/2382)
- [Eventective](https://www.eventective.com/pros/resources/articles/how-to-meet-the-need-for-speed)
- [FCC 2024 ruling](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal)
- [FCC TCPA](https://www.fcc.gov/general/telemarketing-and-robocalls)
- [Federal Register broker transparency](https://www.federalregister.gov/documents/2025/02/18/2025-02707/transparency-in-property-broker-transactions)
- [First Research via BVR](https://www.bvresources.com/articles/first-research-us-industry-profile/painting-wall-covering-contractors)
- [FleetOwner](https://www.fleetowner.com/news/economics/article/55417315/trucking-by-the-numbers-overview-and-economics-for-the-trucking-industry-in-2026)
- [FleetOwner](https://www.fleetowner.com/research/truck-by-numbers/media-gallery/55338098/trucking-by-the-numbers-2025-overview-carrier-composition-costs-and-impact)
- [FleetOwner, late-Dec peak](https://www.fleetowner.com/news/rates/news/55340227/spot-rates-rise-sharply-as-trucking-market-enters-late-december-peak-season)
- [FMCSA financial responsibility](https://www.fmcsa.dot.gov/sites/fmcsa.dot.gov/files/2024-12/Broker%20FF%20Extension%20Final%20Rule%20CLEAN%20for%20A2%20signature%20121324.pdf)
- [FreightWaves](https://www.freightwaves.com/news/predatory-towing-is-turning-routine-truck-accidents-into-six-figure-financial-events)
- [FSRA](https://www.fsrao.ca/industry/mortgage-brokering)
- [FSRA 2025–26 supervision plan](https://www.fsrao.ca/industry/mortgage-brokering/regulatory-framework/supervision/mortgage-brokering-sector-supervision-plan-2025-26)
- [FTC/FMCSA comment](https://www.transportation.gov/sites/dot.gov/files/2024-02/FTC%20FMCSA%20Comment%202.7.24.pdf)
- [G2 TowManager](https://www.g2.com/products/computer-communications-sciences-towmanager/pricing)
- [Generac](https://www.generac.com/home-standby-generators/dealers/dealer-tiers)
- [Generac Q3 2025 call](https://www.insidermonkey.com/blog/generac-holdings-inc-nysegnrc-q3-2025-earnings-call-transcript-1637223/)
- [GMI US home standby](https://www.gminsights.com/industry-analysis/us-home-standby-gensets-market)
- [Harvard JCHS](https://www.jchs.harvard.edu/blog/bigger-market-more-players-what-20-years-data-reveal-about-remodeling-industry)
- [Hatch, home-improvement stats ($12k average job, 2020)](https://www.usehatchapp.com/blog/home-improvement-stats-2021)
- [HCP Tradewire](https://www.housecallpro.com/resources/home-service-industry-news-tradewire-issue-45/)
- [Home Service Hound](https://homeservicehound.pages.dev/blog/average-home-service-ticket-prices-2025)
- [HomeAdvisor](https://www.homeadvisor.com/cost/electrical/install-a-generator)
- [HomeAdvisor](https://www.homeadvisor.com/cost/garages/repair-a-garage-door)
- [HomeAdvisor fire](https://homeadvisor.com/cost/disaster-recovery/repair-fire-and-smoke-damage)
- [HomeGuide](https://www.homeguide.com/costs/towing-service-cost)
- [HomeGuide snow](https://homeguide.com/costs/lawn-care-prices)
- [HoneyBook](https://www.honeybook.com/blog/customer-responsiveness)
- [HoneyBook](https://www.honeybook.com/business-type/events)
- [HoneyBook AI features](https://www.honeybook.com/blog/honeybook-ai-features)
- [Housecall Pro](https://www.housecallpro.com/resources/missed-calls/)
- [Housecall Pro](https://www.housecallpro.com)
- [Housecall Pro plumbing pricing guide](https://www.housecallpro.com/resources/marketing/how-to/how-to-price-plumbing-jobs/)
- [Housecall Pro, HVAC repair economics](https://www.housecallpro.com/resources/hvac-industry-trends/)
- [HousingWire](https://www.housingwire.com/articles/nar-2026-member-profile-experience/)
- [HousingWire](https://www.housingwire.com/articles/loan-officer-growth-2025/)
- [Houzz](https://www.houzz.com/magazine/5-home-renovation-spending-trends-to-know-about-in-2025-stsetivw-vs~181265199)
- [Houzz & Home 2026 study](https://st.hzcdn.com/static/econ/2026_U.S._Houzz_and_Home_Study_RenovationTrends.pdf)
- [Hyperleap summary](https://hyperleap.ai/blog/real-estate-lead-response-statistics-2026)
- [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/heating-air-conditioning-contractors-united-states/)
- [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/plumbers-united-states/)
- [IBISWorld](https://www.ibisworld.com/united-states/market-research-reports/plumbers-industry/)
- [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/roofing-contractors-united-states/)
- [IBISWorld](https://www.ibisworld.com/united-states/industry/roofing-contractors/198/)
- [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/damage-restoration-services-united-states)
- [IBISWorld](https://www.ibisworld.com/industry-statistics/market-size/damage-restoration-services-united-states/)
- [IBISWorld](https://www.ibisworld.com/united-states/industry/damage-restoration-services/6278/)
- [IBISWorld](https://www.ibisworld.com/industry-statistics/number-of-businesses/garage-door-installation-united-states/)
- [IBISWorld](https://www.ibisworld.com/united-states/industry/garage-door-installation-in-the-us/4855/)
- [IBISWorld](https://www.ibisworld.com/united-states/number-of-businesses/landscaping-services/1497/)
- [IBISWorld CA](https://www.ibisworld.com/canada/industry/heating-air-conditioning-contractors/1945/)
- [IBISWorld CA](https://www.ibisworld.com/canada/number-of-businesses/plumbing/1946/)
- [IBISWorld CA](https://www.ibisworld.com/canada/industry/plumbing/1946/)
- [IBISWorld CA](https://www.ibisworld.com/canada/market-size/plumbing/)
- [IBISWorld CA](https://www.ibisworld.com/canada/number-of-businesses/electricians/189/)
- [IBISWorld CA](https://www.ibisworld.com/canada/industry/electricians/189/)
- [IBISWorld CA market size](https://img3.ibisworld.com/canada/market-size/trade-show-event-planning/1502)
- [IBISWorld Canada](https://www.ibisworld.com/canada/number-of-businesses/roofing-contractors/198/)
- [IBISWorld Canada](https://www.ibisworld.com/canada/number-of-businesses/landscaping-services/1497/)
- [IBISWorld Canada](https://script.ibisworld.com/canada/market-size/landscaping-services/1497)
- [IBISWorld Canada trade show & event planning](https://www.ibisworld.com/canada/number-of-businesses/trade-show-event-planning/1502)
- [IBISWorld employment](https://www.ibisworld.com/united-states/employment/automobile-towing/1206/)
- [IBISWorld fence construction, businesses](https://www.ibisworld.com/united-states/number-of-businesses/fence-construction/2022)
- [IBISWorld market size](https://www.ibisworld.com/united-states/market-size/plumbers/1946)
- [IBISWorld market size](https://www.ibisworld.com/united-states/market-size/fence-construction/2022)
- [IBISWorld market size](https://www.ibisworld.com/united-states/market-size/landscaping-services/1497/)
- [IBISWorld painters](https://www.ibisworld.com/united-states/number-of-businesses/painters/187/)
- [IBISWorld painters market size](https://img3.ibisworld.com/united-states/market-size/painters/187)
- [IBISWorld party & event planners](https://ibisworld.com/industry-statistics/number-of-businesses/party-event-planners-united-states)
- [IBISWorld US](https://www.ibisworld.com/industry-statistics/number-of-businesses/electricians-united-states/)
- [IBISWorld US](https://www.ibisworld.com/united-states/market-research-reports/electricians-industry/)
- [IBISWorld US](https://www.ibisworld.com/united-states/industry/automobile-towing/1206/)
- [IBISWorld US market size](https://www.ibisworld.com/united-states/market-size/party-event-planners/4414/)
- [IBISWorld US towing](https://www.ibisworld.com/united-states/number-of-businesses/automobile-towing/1206)
- [Inch Calculator](https://www.inchcalculator.com/backup-generator-cost-guide/)
- [Inman](https://inman.com/2024/10/07/forget-mega-teams-half-of-all-teams-have-6-or-fewer-members)
- [Inman 2024](https://inman.com/2024/07/30/delprete-secret-shopper-sting-reveals-agents-lose-hosts-of-leads)
- [Invoca](https://www.invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses)
- [Invoca 2026 benchmark](https://invoca.com/reports/the-invoca-home-services-lead-conversion-benchmarks-report-2026)
- [Invoca blog](https://invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses)
- [ISED 238](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/238)
- [ISED 23821](https://ised-isde.canada.ca/app/ixb/cis/performance/23821)
- [ISED 56173](https://ised-isde.canada.ca/app/ixb/cis/performance/56173)
- [ISED Canadian Industry Statistics 48841](https://ised-isde.canada.ca/app/ixb/cis/summary-sommaire/48841)
- [ISED Canadian Industry Statistics, 23832](https://ised-isde.canada.ca/app/ixb/cis/performance/23832)
- [ISED CIS 2361](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/2361)
- [ISED CIS 2381](https://ised-isde.canada.ca/app/ixb/cis/businesses-entreprises/2381)
- [ISED summary 484](https://ised-isde.canada.ca/app/ixb/cis/summary-sommaire/484)
- [iVvy](https://www.ivvy.com/blog/5-ways-slow-responses-hurt-your-venue/)
- [JCHS LIRA](https://www.jchs.harvard.edu/press-releases/remodeling-growth-slow-sharply-early-2027)
- [JCHS LIRA earlier release](https://www.jchs.harvard.edu/press-releases/remodeling-spending-poised-further-slowdown)
- [JLC, sales and marketing metrics of remodeling firms](https://www.jlconline.com/remodeling/sales-and-marketing-metrics-of-remodeling-firms_o/)
- [Jobber](https://getjobber.com)
- [Jobber blog](https://www.getjobber.com/?p=41276)
- [Jobber forum thread](https://community.getjobber.com/discussions/operations-forum/ai-receptionist-vs-outsourced-vs-owners/7842)
- [Jobber vs Housecall Pro](https://theaicareerlab.com/blog/jobber-vs-housecall-pro)
- [JobNimbus KPIs](https://jobnimbus.com/blog/roofing-kpis)
- [JustCall](https://justcall.io/blog/best-ai-receptionist-for-hvac.html)
- [JustCall, electricians](https://justcall.io/blog/best-ai-answering-services-for-electricians.html)
- [Kokoquest](https://www.kokoquest.com/lists/roofing-contractors)
- [leadPops](https://leadpops.com/blog/speed-to-lead-mortgage)
- [LMN](https://golmn.com)
- [Logistics Mgmt](https://www.logisticsmgmt.com/article/december_spot_truckload_activity_sees_gains_to_end_2025/Rates)
- [Luxury Presence](https://www.luxurypresence.com/blogs/lofty-pricing/)
- [Luxury Presence](https://www.luxurypresence.com/?p=43383)
- [Macha on Avoca](https://www.getmacha.com/blog/avoca-ai-pricing-explained)
- [MarketingLTB, remodeling marketing statistics (vendor)](https://marketingltb.com/blog/statistics/remodeling-marketing-statistics/)
- [MaxDispatch](https://maxdispatchservice.com/how-many-trucking-companies-in-the-us/)
- [MBA Newslink / Inside Mortgage Finance](https://newslink.mba.org/?p=266456)
- [MightyCall](https://www.mightycall.com/blog/research-businesses-arent-answering-the-phone-as-much-as-they-think/)
- [Mordor](https://www.mordorintelligence.com/industry-reports/united-states-landscaping-market/market-size)
- [MPC 2026 Broker Advantage](https://mortgageproscan.ca/docs/default-source/marcomms/consumer-reports/2026-mpc_the-broker-advantage_en.pdf)
- [NAHB Eye on Housing](https://eyeonhousing.org/2025/07/residential-remodelers-outnumber-single-family-builders-in-the-u-s/)
- [NAHB, median revenue of NAHB remodelers (2025 member census)](https://www.nahb.org/blog/2026/09/residential-remodelers-nahb-census-data)
- [NAR 2026 Member Profile](https://www.nar.realtor/news/economists-outlook/the-feature-sheet-2026-member-profile)
- [NMP](https://nationalmortgageprofessional.com/blog/speed-response-mortgage-leads-130-lender-study)
- [NMP](https://nationalmortgageprofessional.com/news/uwm-reports-1634b-total-origination-volume-2025)
- [NMP Q1](https://nationalmortgageprofessional.com/news/uwm-delivers-449b-q1-returns-profit-broker-strategy-ai-and-refi-surge-drive-growth)
- [Olivier Consulting](https://christopholivierconsulting.com/?p=22560)
- [OpenPhone](https://www.openphone.com/answering-service/roofing)
- [PaintScout](https://www.paintscout.com)
- [Phone2](https://www.phone2.io/post/ai-receptionist-for-contractors)
- [Pipeline](https://pipelineon.com/blog/marketing-spend/)
- [PM Mag on missed calls](https://www.pmmag.com/articles/107694-the-hidden-cost-of-missed-calls-for-plumbers)
- [poidata.io](https://poidata.io/report/fence-contractor/canada)
- [Policygenius](https://www.policygenius.com/auto-insurance/how-much-does-towing-a-car-cost)
- [Propmodo](https://propmodo.com/real-estate-brokerages-fail-to-capture-two-thirds-of-inbound-leads/)
- [RealEstateNews](https://realestatenews.com/2024/10/12/bigger-teams-spend-more-but-their-agents-make-more)
- [RealScout/T3 Sixty Teams Report](https://learn.realscout.com/theteamsreport/)
- [Redfin](https://redfin.com/news/commissions-q3-2025/)
- [Redfin via search results](https://www.redfin.com/news/?p=83217)
- [Roofers Coffee Shop](https://www.rooferscoffeeshop.com/post/roofing-benchmarks-that-reveal-hidden-growth-gaps)
- [Roofr](https://roofr.com/blog/roofing-sales-metrics-to-track)
- [Roofr](https://roofr.com/masterclass/ai-receptionist-demo)
- [Sameday](https://sameday.ai/pricing)
- [Service Direct](https://blog.servicedirect.com/home-service-call-performance-report)
- [Service Fusion citing IBISWorld](https://www.servicefusion.com/?p=4792)
- [ServiceAgent](https://serviceagent.ai/blogs/ai-receptionist-for-roofing/)
- [ServiceTitan](https://www.servicetitan.com/toolbox/state-of-the-trades/trends/hvac-summer-after-hours-call-spike)
- [ServiceTitan](https://www.servicetitan.com/blog/bill-joplins-superior-plumbing-ai-virtual-agent)
- [ServiceTitan](https://www.servicetitan.com/blog/five-roofing-business-outcomes-product-updates)
- [ServiceTitan booking-rate data](https://www.servicetitan.com/blog/data-call-booking-rates)
- [Signpost](https://www.signpost.com/blog/best-virtual-receptionist-services-for-roofing-companies)
- [simPRO stats](https://simprogroup.com/blog/electrical-industry-statistics-2026)
- [Solvea](https://solvea.cx/blog/best-ai-receptionist-for-plumbing)
- [StartBusinessByState](https://startbusinessbystate.com/?p=24102)
- [startbusinessbystate citing Census](https://startbusinessbystate.com/landscaping-industry-statistics/)
- [Stealth Agents summary](https://stealthagents.com/research/home-services-missed-call-revenue-statistics-2026)
- [The Knot 2025 Real Weddings Study](https://www.theknot.com/content/how-much-do-wedding-planners-charge)
- [Trillet](https://trillet.ai/blogs/best-ai-answering-service-for-trades-2026)
- [Tripleseat](https://tripleseat.com)
- [Trucking Dive](https://www.truckingdive.com/news/dat-dry-van-contract-rates-remain-stagnant-two-years/803071/)
- [Wealth Professional](https://www.wealthprofessional.ca/news/industry-news/nearly-two-in-five-canadians-now-pick-a-broker-for-their-mortgage-survey/393120)
- [WebFX roofing benchmarks](https://www.webfx.com/blog/home-services/roofing-marketing-benchmarks/)
- [Webtonic](https://www.webtonic.io/blog/roofing-analytics-statistics)
- [Webtonic](https://www.webtonic.io/blog/roofing-marketing-dashboards-statistics)
- [webtonic benchmarks](https://www.webtonic.io/blog/painting-digital-marketing-statistics)
- [Zola](https://www.zola.com/expert-advice/how-much-do-wedding-coordinators-cost)