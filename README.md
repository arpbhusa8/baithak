# Baithak — the LLM Council 🪑

> **बैठक** (*baithak*) — a sitting, a gathering, a council convened to decide.

A Claude Code / Claude Agent **skill** that runs any high-stakes question through a
council of **five independent AI advisors**. They analyze it separately, peer-review
each other **anonymously**, and a **chairman** synthesizes one clear verdict.

Adapted from [Andrej Karpathy's LLM Council](https://github.com/karpathy/llm-council) idea.

---

## What this is

Language models are **agreeable**. Ask one for an opinion and it tends to validate the
framing you handed it — you get confirmation, not insight.

Baithak breaks that. It forces **structured disagreement**:

1. **Five advisors** with deliberately different thinking styles answer the same
   question independently — they never see each other's work.
2. Their answers are **anonymized (A–E)** and sent back out for **blind peer review** —
   each advisor critiques the others without knowing who wrote what.
3. A **chairman** reads everything and produces a single verdict — including blind spots
   that *no individual advisor caught alone*.

The peer-review stage is the whole point. It is what makes this more than "ask the model
five times."

### The five advisors

| Advisor | Job |
|---|---|
| 🦴 **The Contrarian** | Hunts for fatal flaws and what will fail. |
| 🧱 **The First Principles Thinker** | Strips assumptions. What is *actually* being solved? |
| 🚀 **The Expansionist** | Finds hidden upside, the 10x version, missed opportunity. |
| 👤 **The Outsider** | Fresh eyes, no domain expertise. Asks the dumb question. |
| 🔧 **The Executor** | Feasibility and Monday-morning first steps. |

The tension between these five is what surfaces blind spots.

---

## When to use it

✅ **Good fit — high-stakes decisions with genuine uncertainty:**
- Pricing strategy, business model changes
- Pivots, positioning, go-to-market calls
- Architecture bets, build-vs-buy, hiring
- "Should we do X?" where reasonable people would disagree

❌ **Not a fit:**
- Factual lookups (one correct answer)
- Creative tasks with a single intended output
- Trivial / low-stakes choices (baithak is overkill — just ask directly)

---

## Installation

This is a **user-scope skill** — install once, available in every project.

```bash
git clone https://github.com/arpbhusa8/baithak.git ~/.claude/skills/baithak
```

Or drop `SKILL.md` into `~/.claude/skills/baithak/SKILL.md` manually. Restart your Claude
Code session so the skill loads at startup.

> Per-project install: clone into `.claude/skills/baithak` inside the repo instead.

---

## How to use

Invoke it any of these ways:

```
/baithak Should we drop our free tier and go paid-only?
```

…or just say it in plain language — the skill triggers on:

- "baithak this"
- "council this" / "run the council" / "convene the baithak"
- "war room this"
- "pressure-test this" / "stress-test this"
- "debate this"

---

## Expected input

A **decision or claim with stakes and a point of view to test.** Best results when you
include:

| Provide | Why |
|---|---|
| The actual decision / question | The thing to pressure-test |
| Relevant constraints | budget, timeline, team size, runway |
| Your goal | what "good" looks like |
| Any leaning you have | so the council can attack or defend it |

**Good input:**
> "We're a 4-person bootstrapped SaaS at $12k MRR. Considering dropping the free tier to
> push paid conversions. Runway is 9 months. Should we?"

**Weak input (skill will ask one clarifying question first):**
> "Is paid-only good?"  ← no stakes, no context, nothing to test.

---

## Expected output

A single **chairman's verdict** in this fixed structure:

```
## Baithak verdict — <the decision>

### Where the council agrees
- convergent points all advisors landed on

### Where the council clashes
- the genuine disagreements, stated fairly (both sides)

### Blind spots the council caught
- what the anonymous peer review surfaced that no single advisor saw

### Recommendation
- clear, direct answer. The chairman MAY override the majority
  if the minority's reasoning is stronger — and says so when it does.

### The one thing to do first
- a single concrete next step
```

You can also ask to see the raw advisor responses or the peer reviews if you want the
full transcript instead of just the synthesis.

---

## How it works under the hood

```
        your decision
              │
        ┌─────▼─────┐  Stage 1: Frame
        │  chairman │  (sharpen into a real decision)
        └─────┬─────┘
              │ same question → 5 agents, in parallel, isolated
   ┌────┬─────┼─────┬────┐    Stage 2: Convene
   ▼    ▼     ▼     ▼    ▼
 Contr 1stP  Expan Outs Exec
   │    │     │     │    │
   └────┴──┬──┴─────┴────┘
           │ answers anonymized A–E
   ┌────┬──┼──┬────┐         Stage 3: Anonymous peer review
   ▼    ▼  ▼  ▼    ▼   (each reviews all five, blind)
 R1   R2  R3 R4   R5
   └────┴──┬──┴────┘
           ▼
       ┌───────┐               Stage 4: Synthesis
       │chairman│ → verdict
       └───────┘
```

Stages 2 and 3 each fan out five subagents concurrently. Advisors stay genuinely
independent; persona identity never leaks into the blind review.

---

## License

MIT. Use it, fork it, change the personas, add a sixth advisor.
