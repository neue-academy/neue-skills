# Evidence Ledger: separating data from assumption

## Contents
1. Why a ledger
2. Tags and IDs
3. The inference ladder check
4. Contradictions and silences
5. Assumption map (riskiest first)
6. Ledger format
7. Common mistakes

## 1. Why a ledger
People routinely react to the meaning they attach to facts rather than to the facts themselves. The Ladder of Inference (Argyris and Schön) describes the climb from observable data → selected data → added meaning → assumptions → conclusions → beliefs → action. The ledger stops that climb at each rung so the reader can see which rung every statement sits on.
Source: https://www.uab.edu/humanresources/home/learndev/feed/all-articles/people-skills?view=article&id=1018:the-story-we-tell-ourselves&catid=189

## 2. Tags and IDs
Give each item an ID by type: F1, F2… C1, C2… I1… A1… Q1…

| Tag | Meaning | Test question |
|---|---|---|
| [F] | Fact: observable or verifiable | Could a third party check it? |
| [C] | Client claim: said, not evidenced | Is it an opinion, a belief or a self-assessment? |
| [I] | Inference: my interpretation | Which F and C items does it rest on? |
| [A] | Assumption: a gap I filled | What happens if it is wrong? |
| [?] | Unknown that matters | What exact question resolves it? |

Rules:
- A client quote of a number ("we have 40k users") is [C] unless a source is shown, such as a dashboard export or a public figure.
- Superlatives and self-assessments ("our product is the most intuitive", "our users love it") are always [C].
- Your own reading of the client's website or product is [F] only for what is literally there ("the homepage headline says 'chat with your team'"). Anything you judge from it ("the site feels outdated") is [I].

## 3. The inference ladder check
For every [I], write the chain: F/C items → meaning added → conclusion. If a rung is missing, the inference becomes an [A].

## 4. Contradictions and silences
- **Contradiction**: C3 "our buyers are enterprise CTOs" against C7 "most sign-ups are freelancers". Never resolve it yourself. Note both, give your best reading as an [I], and ask the client.
- **Silences**: the questionnaire never mentions competitors, the sales process, who signs off, the current conversion metric, or real user quotes. List them. A silence is often where the problem lives.

## 5. Assumption map (riskiest first)
Plot every [A] and every key [C] on two axes: **importance** (if wrong, does the direction collapse?) and **evidence** (how much observable support exists?). Riskiest = high importance, low evidence. Sort each one into desirability (do people want it?), viability (does it work for the business?) or feasibility (can it be built or delivered?). Each riskiest item gets one validation route: a client question, a data request, five user calls, or a quick prototype test.
Source (assumption mapping, David Bland): https://www.youtube.com/watch?v=xOx7lBN2SbM

## 6. Ledger format

| ID | Statement (quote where possible) | Tag | Source in input | Confidence | Notes / chain |
|---|---|---|---|---|---|
| C1 | "We need a more immersive website" | C | Q4 answer | — | Solution-ask; need behind it unknown |
| F1 | Homepage headline: "Simple chat for small teams" | F | Live site | High | — |
| C2 | "The platform now covers planning, docs and automation" | C | Call, 12:40 | Medium | Check against product UI |
| I1 | The site describes the old product | I | F1 + C2 | Medium | If C2 holds, the gap is large |
| A1 | Demo requests are the primary conversion | A | — | Low | Ask: "Which action counts as success?" |
| Q1 | Current demo-request rate? | ? | — | — | Data request |

## 7. Common mistakes
- Tagging everything [F] because the client wrote it down. Writing it down does not make it verified.
- Leaving out [A] items to look confident. Hidden assumptions are the main cause of beautiful work that misses the problem.
- Ledgers longer than 40 rows. Merge duplicates and keep the items that matter to the decision.
