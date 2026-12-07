# Slow Spiral: Curriculum Overview

The 10-year, all-fields lane of Project X. The module-by-module plan is [`Polymath_10_Year_Curriculum.xlsx`](Polymath_10_Year_Curriculum.xlsx): 1,000 modules, 100 a year. The 2-year AI lane lives in [`fast-lane/`](../fast-lane/README.md).

## Mixing with the Fast Lane (Dec 2026 to Dec 2028)

- **Daily floor stays:** 15 minutes a day, working through the xlsx rows in order.
- **Q&A mix:** about 1 in 5 of Claude's Q&A questions or readings come from the current xlsx rows, to keep the wide lane alive and mix things up.
- **No double work:** a Tier 2 row that the Fast Lane already covers in depth counts as done here.
- **Deep passes move later:** Tiers 3 to 7 keep their survey pass, but their deep passes start after Dec 2028.

## Progress

Current row: **12** (Abacus single-digit addition, page 1 of 2 done). Slow Spiral questions answered: **2**. Rows 1 to 9 are touch typing practice or math the Fast Lane covers in Q1. Row 3 (vectors) is in progress through Fast Lane Week 1.

## Field list

Root node - the disciplines in scope. This list can grow; nothing gets removed from it.

Software Engineering & System Design · IT & Hardware Engineering · Network Engineering & Cybersecurity · Statistical Data Analysis, Data Visualization & Database Management · Data Engineering & Big Data Technology · Data Science, Machine Learning Mathematics & Research · ML Engineering, Cloud Deployment & Productionization · LLM, Generative AI & Agentic AI Technology · GPU Programming · Mathematical Science & Engineering · Abacus Mathematics · Vedic Mathematics · Quantitative Trading & Finance · Financial Analysis & Econometrics · Biological Science & Engineering · Neuroscience & Neuropsychology · Neuro-engineering & Brain-Machine Interfaces · Robotics & Ground-based Autonomous Systems Engineering · Drones & Autonomous Aerial Vehicle Design · Electronics & Electrical Engineering · Materials Science & Engineering · Chemistry & Chemical Engineering · Nanotechnology & Nanomaterials Engineering · Rocket Engineering · Satellite & Space Systems Engineering · Engineering Physics & Astronomy · Quantum Computing

**Future fields under consideration** (not yet scheduled): Touch Typing *(pulled forward into Tier 0 - trivial and high-leverage)* · Behavioral Psychology *(scheduled in Tier 3)* · Information Theory *(Tier 2)* · Deep Learning & Reinforcement Learning *(Tier 2)* · Graph Learning *(Tier 2)* · Evolutionary Computation *(Tier 2)* · Special Relativity *(Tier 6)* · V1.0+: Nuclear Physics, General Relativity, Quantum Physics, Particle Physics *(all Tier 7)*

## Tier design logic

Simple → complex, Occam's Razor. Each tier is a prerequisite substrate for the next:

- **Tier 0 (Universal substrate):** everything below needs math, typing speed, and the ability to build software. Cheapest wins first.
- **Tier 1 (Data & compute core):** the substrate the agent itself runs on.
- **Tier 2 (Intelligence core):** directly drives X.3 (agent code) and X.4 (papers) - the fastest place the agent gets measurably smarter.
- **Tier 3 (Money & behavior):** feeds X.5 (trading) directly.
- **Tier 4 (Life & mind):** richest source of transferable X.2 axioms (biological learning systems).
- **Tier 5 (Physical & materials engineering):** needs Tier 0/2 math and Tier 4 sensorimotor concepts; good synthesis projects (robotics, drones).
- **Tier 6 (Frontier physics & space):** heaviest math prerequisites, least urgent for agent metrics.
- **Tier 7 (Hardest peaks):** capped at solid-beginner given the 10-year time budget - Quantum Computing, Quantum/Particle/Nuclear Physics, General Relativity.

## Spiral structure

- **Pass 1 (~Year 1):** shallow survey across every tier in order - vocabulary, core axioms, one toy exercise per field.
- **Pass 2+:** re-enter tiers in the same order at increasing depth, looping back to earlier tiers whenever a later tier's concept requires deeper grounding in an earlier one. Non-linear, but never skips the dependency order on first exposure.

## Cadence & mastery bar

**Cadence:** 15 minutes/day is the non-negotiable floor - keeps the streak, runs the agent, does spaced review of the Axioms Ledger. Deeper blocks (a weekend session) happen opportunistically whenever a new tier or module opens and warrants more than 15 minutes to get started. On the 15-min floor alone, 10 years ≈ 550 hours total - enough for broad intermediate coverage only if the daily floor actually holds; not enough to reach intermediate in every field without periodic deep blocks.

**Mastery bar**, per field:
- **Beginner** - knows the vocabulary and core axioms, can ELI5 the field.
- **Intermediate** - can solve textbook-level problems unaided, has built one working toy project, can read a paper in the field with real comprehension, can teach the topic to someone else.
- **Advanced** - can do original work in the field.

Target: intermediate everywhere except Tier 7 (capped at solid-beginner).

## The X.1-X.6 loop, per module

1. **X.1 Formal** - always. Rigorous treatment + problem sets.
2. **X.2 Conceptual** - always. ELI5 + axioms extracted into the [Axioms Ledger](X2-conceptual/axioms-ledger.md) + the module's **Seedling Log** (below).
3. **X.3 Agent** - conditional. Fires when the module teaches a transferable learning mechanism (state, update rule, feedback, memory).
4. **X.4 Paper** - periodic. Fires when a cluster of X.1-X.3 work accumulates into a real contribution.
5. **X.5 Trading** - conditional. Fires when the module plausibly improves decision-making under uncertainty.
6. **X.6 Recursive review** - periodic, end of each tier. Scans all four seedling logs, decides which seeds are worth promoting into real X.3 code, X.5 experiments, or X.4 paper threads; feeds the answer back into the agent's own learning code.

## Seedling Log (per module, mandatory, kept tight)

Every X.2 write-up ends with exactly four one-liners:

- **X.3 seed:** if this idea touched the agent's learning code, it would look like ___.
- **X.4 seed:** if this became a paper angle, the hook would be ___.
- **X.5 seed:** if this changed how the agent trades, it would be ___.
- **X.6 seed:** if this changed how the agent learns to learn, it would be ___.

Logged verbatim into the `seeds.md` file inside the matching track folder ([X.3](X3-agent/seeds.md), [X.4](X4-papers/seeds.md), [X.5](X5-trading/seeds.md), [X.6](X6-recursive/seeds.md)). Most seeds are never promoted - that's fine.
