# 06 · Critique: HVAC (A) vs real estate teams (B)

**Bottom line:** HVAC's lead comes from churn and scoring choices the team made, not from evidence. With a realistic churn figure, HVAC's unit economics match real estate's or fall below them. The head-to-head test is the right move, but in its current form it is too small to pick a winner, and its timing favours HVAC. Do not build anything specific to one vertical until the test is redesigned and finished.

## 1. Fatal or near-fatal flaws

**a. HVAC's LTV:CAC of 3.4 depends on a churn figure nobody has evidence for.** The 2%/mo churn means clients stay about 50 months. Benchmarks for SEO agency clients put churn at **3.2–6.8%/mo, with clients staying 12–15 months** on average, and small agencies average about 8.6 months ([Focus Digital](https://focus-digital.co/average-marketing-agency-churn/); [FirstPageSage](https://firstpagesage.com/seo-blog/average-customer-retention-rate-for-marketing-agencies/)). A 12-month contract does not give a smooth 2%/mo. It gives a cliff at renewal. I re-ran 05-gtm's own figures:
- With equal churn of 3% for both, LTV:CAC is **A 2.3 vs B 2.1**, effectively a tie.
- With 4.5% for both, it is **A 1.5 vs B 1.4**.
- With a 13-month lifetime for A, LTV is about $2.6k against a $2.9k CAC, **below 1**.

The "3× better business" claim comes from giving the two verticals different churn figures. Even that gap is partly self-inflicted: 05-gtm sells B month to month and A on a 12-month contract. Give B an annual plan (annual = 10× monthly already exists) and most of the churn gap goes away.

**b. HVAC is really an agency bundle, and it does not scale.** About 70% of HVAC's cost to serve is SEO labour, costed at $40/h (05-gtm). If the founder does the SEO, labour should be valued at the $75/h the same model uses for selling time. Cost to serve then rises to about $540 against $537 of revenue, a **gross margin of about 0%**. At 49 clients, SEO alone takes about 245 h/mo, which is more than one full-time person, and that time comes out of selling unless Velogics hires. Real estate is the SaaS-shaped product at 66% gross margin. The ranking rewards the motion that scales least.

**c. The head-to-head is too small to decide anything.** By 05-gtm's own funnel rates, 50 pitches give an expected **2.6 paid trials for A (50 × 15% × 35%) and 2.1 for B**. The bar is 3. Treating trials as random counts (Poisson), the chance of reaching 3 is about **48% for A and 35% for B**. "Neither wins" is the most likely outcome, and a "winner" may just be noise. The window also falls in HVAC's peak season and real estate's slowest months, so B's two extra weeks do not offset the tilt.

## 2. Contradictions between reports
- **Time to sell vs MRR model.** 02-feasibility says HVAC takes 6–8 weeks to be sellable and "misses most of the Dec–Feb heating window". 05-gtm models HVAC at half rate for only months 1–2 and full rate afterwards. That assumes the Jobber integration, including Jobber's marketplace review, is done by month 2. 04-product puts Jobber in v1 at months 2–4.
- **Timing.** 03-market calls peak season a "tailwind". 02-feasibility says the season is mostly missed. The HVAC pilot sends every emergency to a human, so the test does not measure the core value it is pitching (AI handling no-heat calls at 2 a.m.).
- **Real estate client numbers.** 03-market's SOM is 40 teams (about $172k ARR) in 18 months. 05-gtm models 13 teams at month 12 and 22 at month 24 (about $96k ARR).
- **Market size.** 03-market sizes HVAC on 35% of all ~114k North American firms. It sizes real estate only on "~10,000 US FUB teams [ASSUMPTION]". That asymmetry produces the "5× smaller" claim. Meanwhile the brief scores real estate **C3 = 5** on density, which contradicts the market report's small pool.
- **US expansion.** The brief says US FUB teams need "no Canada-specific product work". 05-gtm treats the move to the US as a costly step because of TCPA and 10DLC registration, yet 02-feasibility already budgets 10DLC in B's build. Real estate is a remote SaaS sale on a US-centric CRM, so it could reach the US faster than HVAC's Ontario-first plan, which depends on supply houses and SEO.

## 3. Scoring
The arithmetic checks out (4.30 / 3.90). However, **C6 does not decide this result**, because both verticals score 1. The 0.40 gap comes from **C5 (+0.20), C2 (+0.15) and C4 (+0.15)**, offset by C7 (−0.10).
- HVAC **C5 = 5** rests on one client's self-reported "180+ tune-ups won back", with no baseline. How many of those would have rebooked anyway? A score of 3–4 is defensible.
- Real estate **C2 = 4** sits next to the best pain data in the whole sprint: about 40% of inquiries get no reply. It deserves a 5.
- HVAC **C7 = 4** ignores 10–15 person-weeks of build and the missing Jobber integration. A score of 3 is fairer.

With C5 = 3, C7 = 3 for HVAC and C2 = 5 for real estate, the result is **HVAC 4.00 vs real estate 4.05**. The leader flips on three reasonable judgment calls.

**Is specialising premature?** Four happy clients across four industries tell Velogics nothing about which vertical sells better. The real estate proof (The Reality Group) is not one of the four agency clients. The scoring adds a shortlist and nothing more. The test's data should decide, and the team should drop its prior lean towards HVAC.

## 4. Threats
- **HVAC: the software shops already use is bundling AI voice.** Jobber's AI Receptionist is now a **$29/mo add-on, and unlimited on the Plus plan** ([Jobber help](https://help.getjobber.com/en/articles/receptionistpowered-by-jobber-ai/)). Velogics asks $537 for a product that does not yet integrate with Jobber. Its only defence is the SEO service, which brings back the scaling problem in 1b.
- **Real estate: the CRM-native threat is overstated for FUB teams.** Follow Up Boss's own AI is assistive (summaries, drafts, lead ranking). It does not answer leads by itself, and third-party AI ISAs fill that gap through its integrations ([FUB AI](https://www.followupboss.com/features/ai); [FUB integrations](https://www.followupboss.com/integrations/vocaly-ai)). That directory is also a distribution channel the reports did not consider.
- **HVAC: gas/CO liability.** Neither the insurance cost nor the contract terms that cap liability appear in the cost model.

## 5. Weakest assumptions (likelihood × damage)
1. HVAC churn of 2%/mo. Benchmarks say 3–7%.
2. SEO delivery takes 5 h at $40/h, done by someone other than the founder.
3. The "180+ tune-ups" result is real and would repeat at other shops.
4. 50 pitches can separate the two verticals.
5. The Jobber integration ships by month 2.

## 6. Sales capacity
The ratio between the two verticals' client wins is fixed at 0.16 / 0.095, so the ranking looks independent of capacity. It is not. Under HVAC, delivery hours grow with every client and compete with selling time. If the founder sells and delivers alone [ASSUMPTION], HVAC stalls at about 25–30 clients. A low-touch real estate SaaS motion does not hit that limit. **The less capacity the founder has, the stronger the case for real estate.**

## 7. Failure story
It is mid-2028. Velogics picked HVAC on 3 paid pilots that came from a cold January. Clients bought the bundle for the SEO, and the AI was secondary. Jobber shipped its receptionist at $29 or free, and owners asked why they were paying $537. The SEO work ate the founder's week, so selling stopped at about 20 clients. When contracts came up for renewal, 30% left.

## 8. What would change my mind
- 12 months of the HVAC client's call and booking data, with a baseline, showing the tune-ups were won back by Velogics.
- Renewal history for the 4 current $388/mo clients.
- A test with more pitches (about 100+ each), or one that measures demo rate and pilot results instead of a 3-trial race. Real estate should also be offered on an annual plan.
- The founder's real weekly hours, split between selling and delivery.

=== RESULT ===
AGENT: devils-advocate
IDEA: velogics-vertical
STATUS: succeeded
FILE: ideas/velogics-vertical/06-critique.md
CONFIDENCE: medium
HEADLINE: HVAC's lead comes from an unrealistic 2%/mo churn and three scoring judgments; with equal, benchmark churn the unit economics tie or flip, and the 50-pitch test is too small to pick a winner.
KEY FINDINGS:
- With equal churn, LTV:CAC is a tie (3%: A 2.3 vs B 2.1); at the SEO-benchmark lifetime of 12–15 months, HVAC LTV:CAC falls below 1.
- HVAC is an agency bundle: SEO labour is about 70% of cost to serve, and gross margin is about 0% if the founder's time is costed at $75/h; Jobber now sells AI voice for $29/mo.
- Expected paid trials from 05-gtm's own funnel: A 2.6, B 2.1 against a bar of 3, so the test will most likely end with no winner or a noisy one, and its timing favours HVAC.
- Rescoring HVAC C5 = 3 and C7 = 3 and real estate C2 = 5 gives 4.00 vs 4.05, so the leader flips.
RISKS / OPEN QUESTIONS:
- Founder sales and delivery capacity is unknown; low capacity favours the low-touch real estate SaaS motion.
- The "180+ tune-ups" claim has no baseline; renewal history for the current clients is unknown.
- Gas/CO liability insurance and contract terms are not costed.
BLOCKER: The HVAC churn assumption (2%) drives the entire economic gap; it must be rerun at benchmark churn of 3–7% for both verticals, with an annual-plan option for real estate, resolvable by gtm
BLOCKER: The head-to-head is too small (expected 2.6 / 2.1 trials vs a bar of 3) and seasonally tilted; it needs a redesigned sample size or metric, resolvable by gtm
BLOCKER: The "180+ tune-ups" claim needs baseline data before C5 = 5 stands, resolvable by brief (with the founder's client data)
INFLATED_SCORES: brief C5_HVAC (5→3–4), brief C7_HVAC (4→3), brief C3_RE (5→3–4), unit_economics_A (3→2), gtm_clarity_A (4→3)
DEFLATED_SCORES: brief C2_RE (4→5), unit_economics_B (2→2–3 with an annual plan)
=== END ===

---

## Round 2

**Bottom line:** Blockers 1 and 2 are resolved. Blocker 3 no longer blocks a "test, then decide" verdict, but it would still block any verdict that leans HVAC on the scorecard. Three smaller problems remain. The brief's scores have not been revised.

### Blocker status
1. **Churn asymmetry: resolved.** Both verticals are now at 4.5%, with 3/6% and agency-lifetime columns added. I re-derived every row: A 198/0.045/2,900 = **1.52**, B 238/0.045/3,800 = **1.39**, templated A **2.13**, founder-SEO 3 h **0.91**, A at a 12-month life **0.82**. Annual-plan LTVs are also correct (2,140/0.425 = $5.0k → 1.3; 75% renewal → 2.25). The "3×" claim is withdrawn, and the result is a tie.
2. **Test too small and seasonal: resolved.** The n for two proportions checks out (15% vs 9% → ~459 per arm; 15% vs 7.5% → ~277). I re-ran the ±4-point simulation (200k runs) and matched the table within 1 point (82/17/0, 71/28/1, 33/59/8, 18.5/63/18.5). Expected pilots (6.3 / 5.0) and the ~118 h capacity budget are correct. The window is aligned, real estate is scored on rates, and a spring re-check is added.
3. **"180+ tune-ups" baseline: weakened, no longer blocking.** Under "test, then decide", the scorecard no longer picks the vertical; the test does. The claim still props up C5 = 5 in 01-brief, which is unrevised (4.30 vs 3.90). If the master's verdict cites the scorecard lean, this blocks again. The client data would still help as the HVAC case study.

### Still unresolved or new
- **The most likely test outcome is decided by an input nobody has.** At the desk rates, a tie is about 60% likely, and tie rule 2 then turns entirely on founder hours (< or ≥ 20 h/week) and whether an SEO contractor exists. Those facts cost nothing to collect and should be gathered **before** Jan 4, not after Mar 5.
- **HVAC's pilot gate has the same baseline flaw as the 180 tune-ups claim.** "≥ 3 recovered bookings in 30 days" does not separate bookings Velogics recovered from ones the shop would have made anyway. Count only after-hours calls that previously went to voicemail, and compare against the shop's own figure for the same weeks last year.
- **Real estate's re-sized market is a little generous.** It uses "40% on FUB-type CRMs", but v1 integrates only with FUB. It also divides team members by the median team size, and because the mean team is larger than the median, that overcounts teams. The true gap is probably closer to 1.9× than 1.3×. This changes nothing in the decision.
- **Booked-call rate measures demand for a conversation, not the close rate.** A's MRR lead rests on 2.4 vs 1.4 clients/month. The test assumes equal booked-call → pilot conversion (35%), and about 6 vs 5 pilots cannot rank close rates. GTM says so; the master should not read a booked-call win as proof of A's throughput.

**Final scores.** 05-gtm's own scores are now fair (unit_economics A = 2, B = 2; gtm_clarity A = 3, B = 3). The brief's scores are still inflated.

=== RESULT ===
AGENT: devils-advocate
IDEA: velogics-vertical
STATUS: succeeded
FILE: ideas/velogics-vertical/06-critique.md
CONFIDENCE: medium
HEADLINE: The revised GTM fixes the churn asymmetry and the underpowered test (arithmetic and simulation reproduce), so "test, then decide" stands; the tune-up baseline now only weakens the brief's scorecard.
KEY FINDINGS:
- LTV:CAC at 4.5% verified: A 1.52, B 1.39, templated A 2.13, founder-SEO A <1; the economics tie.
- The sample-size maths (~459 / ~277 per arm) and the n = 120 ±4-point simulation reproduce within 1 point; capacity of ~118 h ≈ 15 h/week checks out.
- A tie (~60%) is the most likely outcome, and the tie rule depends on founder hours and SEO-contractor status, which are still unknown.
- The 1.3–1.9× market gap is arithmetically correct but generous to real estate (FUB-only integration, median team size); the real gap is nearer 1.9×.
RISKS / OPEN QUESTIONS:
- HVAC's pilot gate (≥ 3 recovered bookings) has no baseline; it needs a voicemail-only or last-year comparison.
- 01-brief is unrevised (C5 = 5, C7 = 4, real estate C3 = 5; 4.30 vs 3.90) and should not be cited as a lean towards HVAC.
BLOCKER: none (conditional: if the verdict relies on the brief's HVAC lead rather than the test, the unbaselined "180+ tune-ups" claim blocks again, resolvable by brief with the founder's client data)
INFLATED_SCORES: brief C5_HVAC (5→3–4), brief C7_HVAC (4→3), brief C3_RE (5→3–4)
DEFLATED_SCORES: brief C2_RE (4→5)
=== END ===
