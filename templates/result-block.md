# RESULT block (every specialist ends its reply with this)

This is the message contract between specialists and the Master. Keep it short and exact.
The full analysis lives in the file; this block is the typed summary the Master routes on.

```
=== RESULT ===
AGENT: <agent name>
IDEA: <idea_slug>
STATUS: succeeded | partial | failed
FILE: ideas/<slug>/<NN-name>.md
CONFIDENCE: high | medium | low
SCORE: <dimension> = <1-5>   (only for agents that own a scorecard dimension; see templates/scorecard.md; one line per dimension)
HEADLINE: <one sentence: the single most important finding>
KEY FINDINGS:
- <finding 1>
- <finding 2>
- <finding 3>
RISKS / OPEN QUESTIONS:
- <risk or unknown 1>
- <risk or unknown 2>
BLOCKER: none | <a problem serious enough that the idea fails unless it is solved>
=== END ===
```

Rules:
- Scores: 1 = fatal, 2 = weak, 3 = ok, 4 = strong, 5 = exceptional. Be stingy: 4+ needs evidence.
- CONFIDENCE is about the evidence, not the idea. Desk guesses with no sources = low.
- If you could not do the task, say `STATUS: failed` and why in HEADLINE. Never fake it.
