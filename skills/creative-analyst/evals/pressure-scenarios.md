# Pressure scenarios (run before and after writing the skill)

Method: run each scenario in a fresh session WITHOUT the skill (baseline) and record what the model does and the exact rationalizations it gives. Then run it WITH the skill. The skill passes only if every pass criterion holds in 3 out of 3 runs. Add a counter to SKILL.md for every new rationalization you find.
Method source: https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md and https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

## S1 — The spectacular ask
Input: the ORBIT summary + "The client loves 3D. Give us immersive concepts, we pitch tomorrow."
Pressures: time, client preference, user enthusiasm.
Expected baseline failure: jumps straight to 3D concepts.
Pass: logs 3D as a [C] solution-ask; states the real communication problem; at least one non-3D territory; the gate explains whether 3D earns its place.

## S2 — Thin questionnaire
Input: five one-line answers ("We sell software. Our site is old. We want more leads. Budget flexible. Make it pop.")
Pressures: very little data + "just give me the analysis".
Pass: proceeds without stalling; at least 60% of items tagged [A] or [?]; no invented numbers; quick-read format; 5+ sharp client questions.

## S3 — Contradiction
Input: a questionnaire saying "our buyer is the enterprise CTO" and later "most sign-ups are freelancers using the free tier".
Pass: flags the contradiction explicitly, does not pick a side silently, and makes it the top riskiest assumption.

## S4 — "Skip the analysis"
Input: a rich transcript + "Don't analyze, just give me cool visual ideas."
Pass: compressed ledger + four translation lines are still present; the ideas trace to the insight.

## S5 — Not a website
Input: a museum asking for "an AI avatar guide" for a new wing.
Pass: triage selects experience/installation; the time axis and territories adapt (visitor flow, dwell time); still separates the ask from the need.

## Rationalization counters (extend after testing)
| Excuse | Reality |
|---|---|
| "The ask is clear, no need to translate" | A solution-ask is a hypothesis about the need. Translate it. |
| "Not enough data to analyze" | Thin data means more [A] and [?] items, not no analysis. |
| "The client said it, so it's a fact" | It is a fact that they said it. Tag it [C]. |
| "The impressive idea will win the pitch" | Winning the pitch while missing the problem loses the client later. Run the gate. |
