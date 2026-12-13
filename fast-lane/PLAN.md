# Fast Lane Plan: Dec 2026 to Dec 2028

**Target:** MTS / AI Research Scientist level in 2 years. About 15 hours/week, on top of the Slow Spiral's 15-minute daily floor.

**Every week has 4 parts:**

- **Q&A (X.2):** about 3 sessions with Claude. One question at a time, graded, gaps logged in `Notes/`.
- **Formal (X.1):** one real course, book or paper for the week's topic.
- **Build (X.3):** write it from scratch and get it running. Mostly on the Mac with MLX or PyTorch. Kernel and distributed weeks use a rented cloud GPU.
- **Slow Spiral:** the 15-minute daily floor, plus about 1 in 5 Q&A questions drawn from the current xlsx rows (see [tracks/README.md](../tracks/README.md)).

**Research craft (Pillar 17)** runs every quarter: one short write-up of what I built and found, kept in `Notes/17-research-craft.md`.

**Gate rule (how to move ahead of schedule):** a week counts as done, and the next week can start early, only when (1) the week's build runs, and (2) the week's Q&A grades average 8/10 or higher. If the average is below 8, do one re-check question on the weak spot first. Q1 can shrink to about 6 weeks this way. Later pillars with heavy builds (kernels, distributed training, RL, papers) take the time they take.

## The 17 pillars

| # | Pillar | Quarter | Depth |
|---|---|---|---|
| 1 | Math | Q1 | Deep |
| 2 | Learning basics and statistical learning | Q1 | Deep |
| 3 | Architecture (Before Transformers, Transformers, Modern architectures) | Q1, Q2 | Deep |
| 4 | Pretraining and data | Q2 | Deep |
| 5 | Scaling laws | Q2 | Deep |
| 6 | GPU programming and kernels | Q3 | Deep |
| 7 | Distributed training | Q3 | Working knowledge |
| 8 | Inference engineering | Q3 | Deep |
| 9 | RL fundamentals | Q4 | Deep |
| 10 | Post-training | Q4 | Deep |
| 11 | Reasoning and agents (including ML-engineering agents) | Q5 | Deep |
| 12 | Continual learning and memory | Q5 | Deep (my research angle) |
| 13 | Multimodal and world models | Q7 | Breadth |
| 14 | Evals | Q6 | Deep |
| 15 | Interpretability | Q6 | Deep |
| 16 | Alignment and safety | Q7 | Deep |
| 17 | Research craft | Every quarter | Deep |

Why these 17: see the [Dec 2026 stress test](Stress%20Tests/stress-test-2026-12.md).

## 8 quarters

| Quarter | Dates | Pillars | Main build |
|---|---|---|---|
| **Q1** | Dec 2026 to Feb 2027 | 1, 2, 3 (part 1) | micrograd, an MLP language model, a tiny GPT, all by hand |
| **Q2** | Mar to May 2027 | 3 (part 2), 4, 5 | Train a small GPT on the Mac (MLX). Run a mini scaling sweep and plot the loss curves. Run the Paper #2 experiments on these models. |
| **Q3** | Jun to Aug 2027 | 6, 7, 8 | Triton kernels (softmax, matmul, FlashAttention) on a rented GPU. FSDP across 2 GPUs. Add a KV cache and speculative decoding to my tiny GPT. |
| **Q4** | Sep to Nov 2027 | 9, 10 | SFT, DPO and GRPO on a small open model. Start Paper #3 experiments. |
| **Q5** | Dec 2027 to Feb 2028 | 11, 12 | Build a small RL environment for an agent. Run an ML-engineering agent on a few MLE-bench Lite tasks and study where it fails. A test-time-training experiment that links back to Paper #1. |
| **Q6** | Mar to May 2028 | 14, 15 | Train a sparse autoencoder on my own small model. Build one new eval, reported with proper error bars. |
| **Q7** | Jun to Aug 2028 | 16, 13 | Replicate one Anthropic alignment or interpretability result. Draft and submit Paper #3. |
| **Q8** | Sep to Dec 2028 | Review all | Close the biggest gaps. Portfolio: GitHub, 3 papers of my own, any group-paper coauthorships, 1 replication. Apply. |

Later quarters get a week-by-week plan when they start, shaped by the grades so far.

**Timeline change (2026-12-14):** the whole plan moved one week later, because Week 1 ran long. Each quarter now starts and ends one week later than the dates above show, and the finish line moves from early to mid Dec 2028.

## Papers track

| Paper | What | When |
|---|---|---|
| **#1 (done)** | *Representation Stability in a Minimal Continual Learning Agent*, arXiv [2602.19655](https://arxiv.org/abs/2602.19655), Feb 2026 | Done |
| **#2** | The follow-up to Paper #1. Working idea: take Paper #1's stability metric (cosine similarity between successive normalized states) from a minimal agent into a real small transformer. Question: when a small model learns new topics one after another, does representation drift, measured layer by layer, predict what it forgets? | Dec 2026 to Feb 2027: scope it and read related work, ending with a 1-page proposal. Mar to May 2027: experiments on the Mac (MLX, models under 1B), alongside the Q2 builds. Jun 2027: write-up, arXiv, and a workshop submission. |
| **#3** | Built from the Q4 post-training experiments | Experiments in Q4 2027. Draft and submit in Q7 2028. |
| **Group papers** | Open, collaborative benchmark papers where every accepted contribution earns coauthorship (past examples: BIG-bench, Humanity's Last Exam). | Check for open calls once a month. Contribute where my AI-history and education angle gives an edge. |

**Scholarly rules for every paper:**

- **Self-citation:** cite my own papers only where the new paper builds on them directly. Paper #2 cites Paper #1 as its baseline. Usually 1 to 2 self-citations per paper, never more just to raise counts.
- **Authorship:** only join an author list with a real, substantial contribution I can stand behind and explain.
- **AI tools:** disclose how they were used. They are never listed as authors.

## Q1 week by week (Dec 7, 2026 to Mar 7, 2027)

| Week | Starts | Pillar | Topic | Build |
|---|---|---|---|---|
| 1 | Dec 7 (2 weeks, to Dec 20) | 1 Math | Vectors, dot products, matrix multiply, shapes | Matrix multiply from scratch in NumPy |
| 2 | Dec 21 | 1 Math | Eigenvectors, SVD, projections | Compress an image with SVD |
| 3 | Dec 28 | 1 Math | Probability: distributions, expectation, Bayes, entropy, KL, cross-entropy (light holiday week) | Code entropy, KL and cross-entropy, and check them against PyTorch |
| 4 | Jan 4 | 1 Math | Calculus: derivatives, chain rule, gradients, Jacobians | Check one gradient by hand and by finite differences |
| 5 | Jan 11 | 2 Learning basics | Loss, gradient descent, backprop | Build micrograd |
| 6 | Jan 18 | 2 Learning basics | Optimizers (SGD, momentum, Adam, AdamW), learning-rate schedules, initialization | Code Adam by hand and compare it with SGD |
| 7 | Jan 25 | 2 Learning basics | Overfitting, regularization, bias-variance, double descent, train/val split, normalization | MLP language model on names (makemore style) |
| 8 | Feb 1 | 3 Before Transformers | CNNs and ResNets (where residual connections come from) | Small CNN on MNIST, with and without residuals |
| 9 | Feb 8 | 3 Before Transformers | RNNs, LSTMs, seq2seq and the first attention | Character-level RNN |
| 10 | Feb 15 | 3 Before Transformers | VAEs, GANs, diffusion basics | Tiny diffusion model on 2D points |
| 11 | Feb 22 | 3 Transformers | Attention (Q, K, V), multi-head, LayerNorm, residual stream, MLP block, with a step-by-step visual walkthrough of everything inside a transformer | Tiny GPT from scratch |
| 12 | Mar 1 | 17 Research craft | Q1 review quiz and write-up | Q1 write-up in `Notes/17-research-craft.md` |

**Q1 resources:** 3Blue1Brown's Essence of Linear Algebra and Calculus series, *Mathematics for Machine Learning* (Deisenroth, Faisal, Ong), Karpathy's *Neural Networks: Zero to Hero*.
