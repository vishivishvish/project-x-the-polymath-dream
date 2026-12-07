# Stress Test B: Four More Topics (Dec 2026)

**Question:** do these 4 topics need a place in the Fast Lane? Statistical ML, recommender systems, ML-capable agentic systems, time series forecasting.

**How it was run:** 4 targeted web searches, checked against the 17 pillars in [PLAN.md](../PLAN.md).

**Verified column:** YES means the cited page's own text states the claim. It was checked from the text the search tool pulled from that page.

**Result: no new pillars.** 2 topics fold into existing pillars and 2 stay out of the Fast Lane.

| Topic | Verdict | Where it goes | Why | Evidence | Verified |
|---|---|---|---|---|---|
| **Statistical ML** (bias-variance, generalization, double descent, error bars) | Fold in | Pillar 2, renamed "Learning basics and statistical learning", plus error bars in Pillar 14 (Evals) | Frontier labs treat evals as experiments, and reading them right needs statistics. Anthropic has published how to add error bars to evals. | [Anthropic: A statistical approach to model evaluations](https://www.anthropic.com/research/statistical-approach-to-model-evals); [Adding Error Bars to Evals, arXiv 2411.00640](https://arxiv.org/abs/2411.00640v1) | YES |
| **ML-capable agentic systems** (agents that do ML engineering) | Fold in | Pillar 11 (Reasoning and agents) and Pillar 17 (Research craft). Q5 build: run an ML-engineering agent on MLE-bench Lite tasks. | Agents that train models and run experiments are measured directly now, and this ties into AI-automated AI research. | [MLE-bench, ICLR 2025](https://iclr.cc/virtual/2025/oral/31914); [MLE-bench leaderboard, GitHub](https://github.com/openai/mle-bench) | YES |
| **Recommender systems** | Keep out as a pillar. Use as a case study in Pillar 5 (Scaling laws). Recsys itself goes to the Slow Spiral, Tier 2. | Pillar 5 case study, Slow Spiral | Recsys is a huge applied field, but it isn't the "mother framework" of all ML. Its most frontier-relevant lesson is that Meta's generative recommenders treat user actions like tokens, and their quality scales as a power law of compute, like LLMs. | [HSTU / Generative Recommenders, arXiv 2402.17152](https://arxiv.org/pdf/2402.17152v1) | YES |
| **Time series forecasting** | Keep out of the Fast Lane | X.5 Trading testbed and the Slow Spiral | It's applied, not core frontier research. The neat link: Chronos forecasts by tokenizing numbers and training with the same cross-entropy loss as LLMs. The warning: benchmark contamination makes many reported foundation-model wins hard to trust. | [Chronos tokenization and cross-entropy, arXiv 2604.22077](https://arxiv.org/pdf/2604.22077); [Contamination in TSFM evals, arXiv 2610.00589](https://arxiv.org/pdf/2610.00589) | YES |

## Changes made to PLAN.md

- Pillar 2 renamed: "Learning basics" became "Learning basics and statistical learning".
- Pillar 11 renamed: "Reasoning and agents" became "Reasoning and agents (including ML-engineering agents)".
- Q1 Week 7 topic: added bias-variance and double descent.
- Q5 build: added running an ML-engineering agent on a few MLE-bench Lite tasks.
- Q6 build: the new eval must be reported with proper error bars.
