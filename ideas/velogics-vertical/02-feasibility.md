# 02 · Feasibility: HVAC (A) vs real estate teams (B)

**Verdict:** Both can be built by Velogics. **Real estate is closer to sellable now (about 2–4 weeks).** It already has FUB, MLS sites and a live client. **HVAC needs about 10–14 person-weeks**: a field-service integration and an emergency-safe voice flow. HVAC also carries the higher liability risk.

## Contender A: HVAC

**Product gaps**
- **Jobber**: public GraphQL API with OAuth. Apps reach its 300k+ customers through an App Marketplace after App Review. This is the right first integration (Jobber dev docs). A third-party source claims full API use needs a premium tier; this is unverified.
- **Housecall Pro**: the API is available **only on the MAX plan**, uses per-account API keys and has no partner programme. HCP says it will not support custom integrations. That leaves out many small shops on lower plans.
- **ServiceTitan**: a competitive, application-based marketplace. It requires write-back, a revenue share or minimum fee, and staged certification. Customer-built access needs The Works/Ent Plus. **Skip it**, because the target sub-niche does not use it.
- **Emergency triage and on-call escalation**: needs a hard-coded safety script (gas smell or CO: tell the caller to leave the building and call the gas utility/911, with no AI diagnosis). It also needs no-heat priority rules, a live transfer, an SMS/call page to the on-call tech with an acknowledgement timeout, and a fallback to the owner. This is the riskiest build.
- **Service-area routing**: partly exists ("calendar routing by service/area"). Add postal-code/FSA polygons and an out-of-area polite decline.
- **Maintenance-plan reminders**: Loyalty Manager exists. Add plan membership, equipment age and seasonal tune-up cadence, plus generator service intervals.

**Effort (person-weeks, [ASSUMPTION] one experienced full-stack dev)**

| Item | PW |
|---|---|
| Jobber integration + marketplace review | 3–5 |
| Emergency triage + on-call escalation + testing | 3–4 |
| HCP (MAX) integration | 2–3 |
| Service-area routing | 1 |
| Maintenance-plan/generator reminders | 1–2 |
| **Total** | **10–15** |

**Time to a sellable version:** about 6–8 weeks (triage + Jobber; HCP later). This misses most of the Dec–Feb heating window, so early pilots would have to run with double entry.

**Onboarding load** [ASSUMPTION]: agency plan + voice takes about 15–25 h (site, GBP, call-flow scripting, on-call roster, test calls), then about 4–6 h/mo of SEO. SaaS-only takes about 5–8 h. Voice tuning per shop is the main time cost.

**Operational risks**: a mis-triaged gas/CO call is a safety and liability event. Velogics needs E&O/cyber cover and contract terms that cap liability and make the client responsible for dispatch. Voice uptime is critical at 2 a.m. in January, which depends on ElevenLabs, telephony and LLM availability, so a fail-over to voicemail/forwarding is mandatory. A wrong booking or missed page causes churn quickly.

**Regulatory red flags (flag only)**
- **Inbound** AI answering is low risk. **Outbound** win-back calls/texts are covered by CASL (texts and email need consent; an existing business relationship gives implied consent for 2 years after a purchase) and the CRTC Unsolicited Telecom Rules/National DNCL, where the existing-relationship exemption applies.
- **US:** the FCC's Feb 2024 ruling treats AI voices as "artificial", so **outbound AI calls need prior express consent** (FCC 24-17). Keep outbound to SMS/email or a human.
- **Call recording**: Canada is one-party (PIPEDA still requires notice of purpose). The US target states (NY, OH, MN) are one-party, but Michigan's rule is contested and the all-party states (CA, FL, PA, WA and others) need disclosure. Play a recording notice everywhere.
- **Licensing claims**: website/SEO copy must not claim credentials (Ontario TSSA gas technician certification, US state mechanical licences) that the client lacks.
- **Quebec Law 25** applies only on entering Quebec.

## Contender B: Real estate teams

**Product gaps**
- **Follow Up Boss depth**: an integration exists. To deepen it, map stages, action plans, ponds, lead-source attribution, assigned agent and round-robin, and write AI transcripts back as notes [ASSUMPTION: current depth is basic].
- **Other CRMs**: BoldTrail/kvCORE Public API v2 is **invite-only for partners**. No official Lofty partner API was found, and Sierra is reachable mainly via Zapier. **Stay FUB-only**; Zapier can be a stopgap.
- **Listing data in Ontario**: **CREA DDF** gives technology providers free access under a Data Access Agreement, and members select the provider in a wizard. **TRREB/PropTx** cannot be applied to directly: each brokerage/agent initiates the request, PropTx validates the vendor, and separate IDX/VOW agreements are needed. The paperwork takes weeks per client, not engineering time. The OREB (Ottawa) process is similar [ASSUMPTION].
- **Showing scheduling**: Ontario showings run through BrokerBay/ShowingTime, which have no open booking API [ASSUMPTION]. The AI books a "showing request" on the agent's calendar and the agent confirms in BrokerBay. That is adequate for v1.
- **Text-heavy workflows**: two-way AI SMS conversations, nurture cadences and US 10DLC registration. Missed-call text-back already exists, so this is an extension.

**Effort**

| Item | PW |
|---|---|
| FUB depth (stages, round-robin, notes) | 2–3 |
| Two-way SMS AI + nurture + 10DLC | 2–3 |
| DDF/PropTx listing lookup for the AI ("is 12 Main still available?") | 2–3 |
| Showing-request flow | 1 |
| **Total** | **7–10** |

**Time to a sellable version:** about 2–4 weeks, because it is already sold to The Reality Group. The feed paperwork is the gating item.

**Onboarding load** [ASSUMPTION]: SaaS on an existing IDX site takes about 4–6 h (FUB connect, lead-source routing, scripts). An agency team site with a DDF/PropTx feed takes about 20–30 h, plus 2–4 weeks for board paperwork.

**Operational risks**: the AI may quote wrong listing facts or prices, or make fair-housing-sensitive statements (steering, "good schools"). Agents who don't trust the AI's replies may switch it off. Uptime matters less because leads arrive by text and form, and a fallback to agent notification is easy.

**Regulatory red flags (flag only)**
- **CASL is the bigger exposure here**, because teams text **portal and old-database leads**. An inquiry gives only **6 months** of implied consent, so mass-texting stale FUB ponds is non-compliant.
- **US:** the TCPA applies (consent for autodialled/AI texts; the FCC 2024 AI-voice ruling covers any outbound voice), along with 10DLC carrier rules and two-party-state recording rules.
- **TRESA/RECO**: every ad, including websites, social media and arguably AI-sent messages, must show the RECO-registered brokerage name. The brokerage is responsible for compliance (RECO Bulletins 5.1/5.3), so templates must enforce it.
- **CREA DDF rules**: display only on approved sites, and DDF rules **give no permission to train AI** on listing content. Use only live lookup, never training. In the US, MLS/NAR IDX licences apply per board.
- PIPEDA/Law 25 as for A.

## Comparison

| Dimension | A: HVAC | B: Real estate |
|---|---|---|
| Build to win | 10–15 PW | 7–10 PW |
| Time to sellable | 6–8 wks | 2–4 wks |
| Key integration access | Jobber open; HCP MAX-only; ServiceTitan gated | FUB open; BoldTrail invite-only; Lofty unclear |
| Data licensing | None | DDF free; PropTx per-brokerage agreements |
| Onboarding (SaaS / agency) | 5–8 h / 15–25 h | 4–6 h / 20–30 h + board wait |
| Worst AI failure | Gas/CO emergency mishandled (safety) | Wrong listing info, CASL texting |
| Uptime criticality | Very high (24/7 voice) | Moderate (text/form) |
| Regulatory load | Moderate (outbound, licence claims) | Moderate-high (CASL texting, RECO ads, MLS rules) |
| Existing proof/product fit | Loyalty Manager, 1 client | FUB, MLS sites, live team client |

## Fastest path to a test
- **A:** sell pilots now with call forwarding plus manual entry into Jobber, an "emergency → always transfer to on-call human" rule (no AI triage) and a free 30-day after-hours trial.
- **B:** reuse The Reality Group setup and pitch FUB teams with the SaaS bundle on their existing IDX site. That needs no feed work.

## Sources
- [Jobber Developer Center](https://developer.getjobber.com/docs/) · [Housecall Pro API overview](https://help.housecallpro.com/en/articles/8505035-api-overview) · [ServiceTitan App Marketplace update](https://www.servicetitan.com/blog/app-marketplace-update) · [ServiceTitan approved integration paths](https://help.servicetitan.com/construction/docs/understand-approved-integration-paths-in-servicetitan)
- [CREA DDF Policy & Rules](https://www.crea.ca/files/technology/english/DDFR-Policy-and-Rules-February-2024-ENG.pdf) · [REALTOR.ca DDF technology providers](https://www.realtor.ca/ddf/technology-providers) · [Repliers: PropTx vendor application](https://help.repliers.com/en/article/how-to-apply-as-a-vendor-for-the-first-time-with-proptx-trreb-198ifej/) · [TRREB VOW datafeed](https://oas.trreb.ca/oas/common/VOW_Data_Feed.jsp)
- [kvCORE/BoldTrail API (apis.io)](https://apis.io/providers/kvcore/) · [RECO Bulletin 5.1](https://www.reco.on.ca/getmedia/fc6d0358-a8a1-4e6b-bfaa-2b8c312e1c3b/RECO-Bulletin-5-1-Advertising-requirements.pdf) · [RECO Bulletin 5.3](https://reco.on.ca/agents-and-brokerages/reco-bulletins/reco-bulletin-5-3-advertising-online)
- [FCC: AI-generated voices under TCPA](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal) · [DWT on FCC ruling](https://www.dwt.com/blogs/broadband-advisor/2024/02/fcc-rules-ai-robocalls-subject-to-tcpa-regulation)
- CASL/CRTC points are from general knowledge and were not re-searched in this pass [ASSUMPTION: verify with the `legal` agent].

=== RESULT ===
AGENT: feasibility
IDEA: velogics-vertical
STATUS: succeeded
FILE: ideas/velogics-vertical/02-feasibility.md
CONFIDENCE: medium
SCORE: feasibility_A = 3
SCORE: feasibility_B = 4
HEADLINE: Real estate is sellable in about 2–4 weeks on existing FUB/MLS work; HVAC needs about 10–15 person-weeks (Jobber/HCP integration plus emergency-safe voice) and carries the higher liability risk.
KEY FINDINGS:
- HVAC: Jobber has an open GraphQL API and marketplace; Housecall Pro's API is MAX-plan only; ServiceTitan is gated (rev share, write-back), so skip it.
- HVAC's riskiest build is gas/CO triage and on-call escalation; a wrong call is a safety event and 24/7 voice uptime is critical.
- Real estate: FUB is open but BoldTrail's API is invite-only, so stay FUB-only. Ontario listings come via CREA DDF (free) or PropTx (brokerage-initiated agreements), which takes weeks of paperwork, not engineering.
RISKS / OPEN QUESTIONS:
- CASL 6-month inquiry consent limits AI texting of old real estate leads; RECO requires the brokerage name in all ads; the FCC 2024 ruling requires consent for outbound AI-voice calls in the US.
- Effort estimates assume one experienced developer; team capacity is unstated. The Master should offer the `legal` agent for CASL/TCPA templates and liability terms.
BLOCKER: none
=== END ===
