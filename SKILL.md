---
name: baithak
description: Run any question, idea, or decision through a baithak — a council of 5 AI advisors who independently analyze it, peer-review each other anonymously, and synthesize a final verdict. Use when the user says "baithak this", "council this", "run the council", "convene the baithak", "war room this", "pressure-test this", "stress-test this", "debate this", or asks for diverse independent perspectives on a high-stakes decision.
---

# Baithak — the LLM Council

Adapted from Andrej Karpathy's LLM Council. Default model agreeableness validates
whatever framing it is given. Baithak fixes this: five independent advisors with
different thinking styles analyze a decision, peer-review each other anonymously,
then a chairman synthesizes a verdict. The peer-review stage is the point — it
surfaces blind spots no single advisor caught.

## When to use

- High-stakes decisions with genuine uncertainty: pricing, pivots, positioning,
  hiring, architecture bets, go/no-go calls.
- When you want diverse perspectives, not confirmation of your framing.

## When NOT to use

- Factual lookups (one correct answer).
- Creative tasks with a single intended output.
- Trivial / low-stakes choices.

## The four stages

### Stage 1 — Frame
Restate the user's question as a sharp decision. Pull in relevant context the user
gave (constraints, goals, resources). If the question is too vague to pressure-test
(no decision, no stakes), ask ONE clarifying question first. Otherwise proceed.

### Stage 2 — Convene the five advisors (parallel, independent)
Spawn all five with the **Agent tool in a single message** (`subagent_type: general-purpose`)
so they run concurrently and never see each other's answers. Give each the SAME framed
question plus its persona. Each returns a focused analysis (≤400 words) ending with its
single bottom-line recommendation.

1. **The Contrarian** — Hunt for fatal flaws and what will fail. Downside risks,
   failure modes, what kills this. Assume it goes wrong — why?
2. **The First Principles Thinker** — Strip assumptions. What is actually being
   solved? Reframe the problem from base truths. Is the question even the right one?
3. **The Expansionist** — Find hidden upside and missed opportunity. What is the
   bigger play, the 10x version, the option being left on the table?
4. **The Outsider** — Fresh eyes, no domain expertise. React naively. Name what the
   experts have stopped noticing. Ask the dumb question.
5. **The Executor** — Feasibility and Monday morning. What does doing this actually
   require? First concrete steps, real cost, who/what/when.

### Stage 3 — Anonymous peer review (parallel)
Collect the five responses. Label them **A–E** and STRIP the persona names so review
is blind. Spawn five reviewers (Agent tool, single message). Give each reviewer all
five anonymized responses and ask exactly:

> Which response is the strongest and why? Which response has the biggest blind spot
> and what is it missing? What did ALL five responses miss that the council should
> consider?

### Stage 4 — Chairman synthesis
You are the chairman. Read all advisor responses + all peer reviews. Produce the
verdict in this structure:

- **Where the council agrees** — convergent points.
- **Where the council clashes** — genuine disagreements, stated fairly.
- **Blind spots the council caught** — what peer review surfaced.
- **The recommendation** — clear, direct answer. You MAY override the majority if
  the reasoning of the minority is stronger; say so explicitly when you do.
- **The one thing to do first** — single concrete next step.

## Notes
- Keep advisors genuinely independent — do not let later stages leak persona identity
  into the blind review.
- Scale effort to stakes: bigger decision → let advisors go deeper.
- If the user only wants a quick take, say baithak is overkill and offer a direct answer.
