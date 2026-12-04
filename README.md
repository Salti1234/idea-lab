# Idea Lab: your personal team of AI specialists

Talk to one **Master agent**. It routes your request to a team of specialists, combines their work, and gives
you a decision. Built on Claude Code subagents, following the hierarchical orchestrator pattern from the
[AI Agent Guidebook](https://github.com/ai-curriculum-project/ai-agent-guidebook/tree/main/guides/agents-subagents).

```
                 You (phone · web · desktop)
                           │
                  Master (CLAUDE.md)       plans · routes · combines · handles failures
                           │
 ┌──────────┬──────────┬───┴──────┬─────────┬──────────┬───────┬─────────┐
 Idea      Feasibility Market &   Product   Marketing  Sales   Finance   Prototyper
 Shaper                Competition                                      (landing page
                           │                                             + pitch deck)
                    Devil's Advocate  (attacks everything, max 2 rounds)
```

## Use it from anywhere

1. Open **claude.ai/code** (or the Claude app on phone or desktop → Code).
2. Start a session on this repo.
3. Talk normally, or use the shortcuts:

| Command | What it does |
|---------|--------------|
| `/profile` | 2-minute interview so every agent tailors advice to you. **Do this first.** |
| `/sprint <idea>` | Full idea sprint → GO / PIVOT / KILL scorecard |
| `/ask <question>` | Quick question, routed to just the right specialist(s) |
| `/build <slug>` | Clickable prototype + landing page and/or pitch deck |
| `/ideas` | Your portfolio: verdicts, scores, next tests |
| `/resume <slug>` | Continue a sprint that stopped partway |

## The Idea Sprint

| Step | Who | Output |
|------|-----|--------|
| 1. Shape | idea-shaper | `01-brief.md` → **you approve or edit** |
| 2. Analyse (in parallel) | feasibility · market-competition · product | `02`, `03`, `04` |
| 3. Go-to-market (in parallel) | marketing · sales · finance | `05`, `06`, `07` |
| 4. Critique (max 2 rounds) | devils-advocate | `08-critique.md` |
| 5. Decide | Master | `00-scorecard.md`: score /100, verdict, riskiest assumption, cheapest test |
| 6. Build (on request) | prototyper | `prototype/index.html`, `pitch-deck.html` |

## Memory (state)

| What | Where | Kind of state |
|------|-------|---------------|
| Per-idea work | `ideas/<slug>/` | Intermediate step state (sprints can resume) |
| Portfolio | `ideas/INDEX.md` | |
| About you | `memory/founder-profile.md` | Long-term memory |
| Lessons across ideas | `memory/learnings.md` | Long-term memory |
| Everything that happened | `memory/log.md` | Append-only audit log |

Everything is committed to git, so it follows you across devices and sessions.

## How the agents talk

- The Master passes **file paths, not summaries**, so detail isn't lost along the way.
- Every specialist ends with a typed **RESULT block** (`templates/result-block.md`): status, file, confidence,
  score, headline, findings, risks, blocker.
- The scorecard is built from the RESULT blocks using a fixed rubric (`templates/scorecard.md`), so it
  can't drift into invented findings.

## Customise

- Add a specialist: create `.claude/agents/<name>.md` and add a row to the team table in `CLAUDE.md`.
- Change scoring weights or verdict thresholds: `templates/scorecard.md`.
- Keep the team at ≤ 10 specialists; past that, the guidebook recommends a second tier of sub-masters.
- Fewer approval prompts: add a `.claude/settings.json` allowlist (e.g. web search, writes under `ideas/` and
  `memory/`, git commit and push). This is left for you to decide.
