# Product: Velogics vertical editions (HVAC vs real estate teams)

Built only from existing Velogics agents. Both editions are configuration, templates and one or two integrations, not new products.

## A. HVAC edition ("Velogics Comfort")

**1. Job and magic moment.** Job: "Never lose a no-heat call, and keep my maintenance customers coming back without a dispatcher." Magic moment: the owner wakes up to a text saying "2:14 a.m. no-heat call answered, triaged, on-call tech paged, job booked for 7 a.m. ($ est.)", plus a recording.

**2. Package.**
- Agents: AI Receptionist (voice, core), AI Front Desk (missed-call text-back, booking, CRM), Loyalty Manager, Reputation, Owner Agent; agency site + local SEO. Prospector and Email Assistant excluded.
- Templates/scripts: no-heat/no-cool emergency triage (gas smell or CO alarm → "leave the house, call 911/gas utility" script, never booked as a normal job); after-hours on-call escalation (page tech, retry, fall back to owner); tune-up and maintenance-plan reminders by season (furnace Sept–Oct, A/C Apr–May) and equipment age (10+ yrs → replacement-quote offer); rebate FAQs (Ontario/utility programs, owner-maintained) [ASSUMPTION: owner keeps rebate copy current]; generator service and post-outage check reminders; review request after job close.
- v1 integrations: Google Calendar/Outlook (exists), GBP (exists), SMS paging for on-call; **Jobber** read/write for jobs and customer list (new). Housecall Pro in v2.
- Price: lead offer agency $388 + receptionist $149 = **$537/mo** (12-month); fallback SaaS bundle **$359/mo**. Setup $199 waived on annual.

**3. Onboarding.** Client provides: service area and services list, price ranges/diagnostic fee, on-call roster and escalation phone numbers, emergency rules, customer list with last-service date and equipment age (CSV or Jobber), rebate programs offered, logins for GBP and domain. **Target: voice + text-back live in 48 hours; win-back campaign sent within 7 days.**

**4. MoSCoW (v1).**
- Must: (1) emergency triage + safety script; (2) after-hours on-call escalation with paging; (3) seasonal/equipment-age tune-up campaigns from an imported list; (4) Jobber job/customer sync; (5) weekly owner report "jobs booked, $ recovered".
- Should: generator service plan reminders; rebate FAQ library; review requests after job.
- Could: Housecall Pro sync; replacement-quote follow-up; membership-plan signup and Stripe billing.
- Won't: ServiceTitan integration, dispatch/routing optimisation, technician mobile app.

**5. Roadmap.**
- v0.1 (weeks 0–4): existing HVAC client + 2 pilots; triage/escalation scripts on current platform; CSV import; manual weekly report.
- v1 (months 2–4): Jobber sync, automated owner report, generator templates, packaged onboarding form, case study.
- v2 (months 5–9): Housecall Pro, replacement-quote nurture, plan billing, plumbing/electrical crossover templates.

**6. Metrics.**
- North Star: **booked jobs recovered per client per month** (after-hours/missed calls booked + win-back bookings).
- Inputs: % calls answered < 10 s; after-hours calls → booked rate; tune-up campaign reply → booked rate; escalation success (tech acknowledged < 10 min).
- 90-day pilot bars [ASSUMPTION]: ≥ 3 pilots live in ≤ 48 h; **≥ 15 recovered jobs/client/month** in heating season; zero mishandled safety calls; ≥ 95% calls answered; ≥ 1 pilot signs paid annual; owner-reported ROI ≥ 5× fee.

**7. Risks and cheap tests.**
| Risk | Cheap test |
|---|---|
| Wrong emergency handling destroys trust (value/usability) | 30 scripted test calls (gas, CO, elderly no-heat) before go-live; human review of every emergency call in pilot |
| Double entry without Jobber kills retention | Ask 10 prospects their system; run v0.1 with CSV and log owner complaints |
| "180+ tune-ups" not repeatable | Run win-back on 2 new pilots' lists in 14 days, measure bookings |
| Summer dip → churn after season (retention) | Pre-load A/C campaign; 12-month contract |

## B. Real estate team edition ("Velogics Teams")

**1. Job and magic moment.** Job: "Every lead we pay for gets a fast, human-sounding reply and lands on an agent's calendar, without the team lead chasing agents." Magic moment: a Realtor.ca lead at 9:40 p.m. gets a reply in ~10 s, is qualified, and a showing appears in Follow Up Boss and the agent's calendar before the agent sees the lead.

**2. Package.**
- Agents: AI Front Desk (text/chat/forms, core), Loyalty Manager (sphere and past-client touches), Email Assistant (nurture), Reputation, Owner Agent (team-lead summary); Receptionist optional (+$149); team site + SEO for agency plan. Prospector excluded [ASSUMPTION: CASL/anti-spam risk for cold outreach].
- Templates/scripts: speed-to-lead on portal (Zillow, Realtor.ca) and Facebook/Google lead ads; buyer qualification (timeline, area, budget, pre-approval, agent already?); seller qualification (address, timing, valuation offer); showing booking with round-robin; long-term nurture (monthly listings/market notes for 6–18-month leads, re-qualify on reply); open-house sign-in follow-up; past-client and sphere touches (home anniversary, quarterly market update, referral ask).
- v1 integrations: **Follow Up Boss** (exists; deepen to two-way stages, tags, assignment), Facebook Lead Ads webhook, Google Calendar/Outlook, lead-email parsing for portals. Lofty/BoldTrail in v2.
- Price: lead **SaaS bundle $359/mo** (keep IDX site); agency **$388/mo** for new site, +$149 voice.

**3. Onboarding.** Client provides: FUB API key and agent roster/routing rules, lead sources and their forwarding emails, Facebook page access, qualification questions and areas, agent calendars, past-client/sphere list, brokerage compliance wording. **Target: speed-to-lead live in 24–48 hours** (no new site needed).

**4. MoSCoW (v1).**
- Must: (1) < 30 s reply on all portal/Facebook leads; (2) buyer/seller qualification; (3) showing booking with agent round-robin; (4) two-way FUB sync; (5) team-lead report "appointments set per 100 leads by source".
- Should: long-term nurture; open-house follow-up; past-client/sphere touches.
- Could: voice callback to new leads; CMA/valuation landing pages; Lofty/BoldTrail.
- Won't: IDX/MLS search build, transaction management, agent commission tracking.

**5. Roadmap.**
- v0.1 (weeks 0–4): The Reality Group + 2 Ottawa/GTA FUB teams; reuse existing FUB integration; Facebook webhook.
- v1 (months 2–3): source-level reporting, nurture and open-house templates, onboarding wizard, case study.
- v2 (months 4–8): Lofty/BoldTrail, voice callbacks, US FUB teams, mortgage-broker referral tie-in.

**6. Metrics.**
- North Star: **appointments set per 100 leads**.
- Inputs: median first-reply time; lead → conversation rate; conversation → qualified rate; showing show-up rate.
- 90-day pilot bars [ASSUMPTION]: ≥ 3 teams live in ≤ 48 h; median reply ≤ 30 s; **≥ 8 appointments per 100 leads** (vs. team baseline +50%); ≥ 1 closed deal attributed within 90 days (long cycle; may slip); ≥ 2 of 3 pilots convert to paid.

**7. Risks and cheap tests.**
| Risk | Cheap test |
|---|---|
| Teams already have Lofty/Ylopo AI (value) | Ask 20 FUB teams what replies today; pilot only teams without CRM AI |
| ROI lag: deals close in 3–9 months, churn before proof (retention) | Report appointments weekly; prices as "cost per appointment" vs. lead spend |
| Agents ignore booked showings (usability) | Track agent acceptance in pilot; add SMS nudges |
| 12% result tied to one team's leads | Replay 3 months of another team's leads through scripts |

## Comparison
| Factor | A: HVAC | B: Real estate teams |
|---|---|---|
| Build effort | Medium-high: safety triage, on-call paging, new Jobber integration | Low-medium: FUB exists; templates + Facebook webhook |
| Time to value | Days in winter (first after-hours job); weak in shoulder season | Hours (first instant reply); appointments in week 1 |
| Ease of proving ROI | Easy: booked job = invoice in days; $ visible | Hard: appointment → commission takes months, many touches share credit |
| Stickiness / churn risk | High stickiness: phone number, customer list, plans, 12-month contract; seasonal dip risk | Medium-low: easy to swap for CRM-native AI; market slowdowns cut lead spend |

**Read:** real estate is faster to build and launch; HVAC is easier to prove and stickier. If the trial race ties, HVAC's ROI clarity favours long-term retention.

=== RESULT ===
AGENT: product
IDEA: velogics-vertical
STATUS: succeeded
FILE: ideas/velogics-vertical/04-product.md
CONFIDENCE: medium
HEADLINE: Real estate is the cheaper, faster edition to ship (FUB already integrated), but HVAC proves ROI in days and retains better, provided the emergency-triage and Jobber pieces are built.
KEY FINDINGS:
- Both editions are mostly templates plus 1–2 integrations; no new agents needed.
- HVAC North Star = booked jobs recovered/client/month (pilot bar ≥15 in season); RE North Star = appointments per 100 leads (bar ≥8).
- HVAC needs new build (Jobber sync, on-call paging, safety triage); RE reuses the existing FUB integration and can be live in 24–48 h.
RISKS / OPEN QUESTIONS:
- HVAC: one mishandled gas/CO call could end the vertical; requires scripted safety testing before any pilot.
- RE: commission lag means churn may come before ROI is visible; CRM-native AI (Lofty/Ylopo) can replace it cheaply.
- Pilot bars are desk assumptions; no baseline data yet from either client.
BLOCKER: none (HVAC pilots must not go live without a tested emergency safety script)
=== END ===
