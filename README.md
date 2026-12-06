# Idea Lab: your personal team of AI specialists

Talk to one **Master agent**. It routes your request to a team of specialists, combines their work, and gives
you a decision. Built on Claude Code subagents, following the hierarchical orchestrator pattern from the
[AI Agent Guidebook](https://github.com/ai-curriculum-project/ai-agent-guidebook/tree/main/guides/agents-subagents).

```
                       You (phone · web · desktop)
                                  │
                         Master (CLAUDE.md)     plans · routes · combines · handles failures
                                  │
  Discover        Research          Build             Go-to-market        Challenge         Setup
  ─────────       ─────────         ─────             ────────────        ─────────         ─────
  Idea Shaper     Market &          Product           GTM                 Devil's           Legal
  (scout+shape)   Competition       Sourcing*         (marketing +        Advocate          (on demand)
                  Feasibility       Prototyper         sales + finance)

  * Sourcing joins a sprint only when the idea sells a physical product.
```

## Use it from anywhere

1. Open **claude.ai/code** (or the Claude app on phone or desktop → Code).
2. Start a session on this repo.
3. Talk normally, or use the shortcuts:

| Command | What it does |
|---------|--------------|
| `/profile` | 2-minute interview so every agent tailors advice to you. **Do this first.** |
| `/scout [theme]` | Find new opportunities → ranked shortlist ready to sprint |
| `/sprint <idea>` | Full idea sprint → GO / PIVOT / KILL scorecard |
| `/ask <question>` | Quick question, routed to just the right specialist(s) |
| `/build <slug>` | Clickable prototype + landing page and/or pitch deck |
| `/legal <question>` | Company setup, jurisdiction, licences, contracts, trademarks, privacy |
| `/ideas` | Your portfolio: verdicts, scores, next tests |
| `/resume <slug>` | Continue a sprint that stopped partway |

## The Idea Sprint

| Step | Who | Output |
|------|-----|--------|
| 1. Shape | idea-shaper | `01-brief.md` → **you approve or edit** |
| 2. Analyse (in parallel) | feasibility · market-competition · product · sourcing* | `02`, `03`, `04`, `04b` |
| 3. Go-to-market & business model | gtm | `05-gtm.md` |
| 4. Critique (max 2 rounds) | devils-advocate | `06-critique.md` |
| 5. Decide | Master | `00-scorecard.md`: score /100, verdict, riskiest assumption, cheapest test |
| 6. Next steps (on request) | prototyper · legal | `prototype/index.html`, `pitch-deck.html`, `07-legal.md` |

## Memory (state)

| What | Where | Kind of state |
|------|-------|---------------|
| Per-idea work | `ideas/<slug>/` | Intermediate step state (sprints can resume) |
| Portfolio | `ideas/INDEX.md` | |
| Each venture's profile (kept separate) | `memory/ventures/<venture>.md` (`personal`, `velogics`) | Long-term memory |
| Lessons per venture | `memory/ventures/<venture>-learnings.md` | Long-term memory |
| Everything that happened | `memory/log.md` | Append-only audit log |

Everything is committed to git, so it follows you across devices and sessions.

## How the agents talk

- The Master passes **file paths, not summaries**, so detail isn't lost along the way.
- Every specialist ends with a typed **RESULT block** (`templates/result-block.md`): status, file, confidence,
  score, headline, findings, risks, blocker.
- The scorecard is built from the RESULT blocks using a fixed rubric (`templates/scorecard.md`), so it
  can't drift into invented findings.

## Skills

Some agents preload skills from your Claude account (the `skills:` line in each agent file):

| Agent | Skills |
|-------|--------|
| idea-shaper | validating-customers |
| market-competition | collecting-intelligence |
| gtm | crafting-positioning, running-marketing, executing-sales |
| devils-advocate | management-consulting |
| prototyper | design-taste-frontend |

These are account skills, so they load in the Claude app and claude.ai/code. In VS Code they load only if your
Claude Code there has the same skills; if not, the agents still work using their own written method. To make a
method fully portable, add it as a repo skill under `.claude/skills/<name>/SKILL.md`.

## Customise

- Add a specialist: create `.claude/agents/<name>.md` and add a row to the team table in `CLAUDE.md`.
- Change scoring weights or verdict thresholds: `templates/scorecard.md`.
- The team is 9 specialists in 6 areas, just under the guidebook's limit of ~10 for one master. To add a specialist, merge
  two first, or turn each area into a sub-team with its own sub-master.
- Fewer approval prompts: add a `.claude/settings.json` allowlist (e.g. web search, writes under `ideas/` and
  `memory/`, git commit and push). This is left for you to decide.
