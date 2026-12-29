# Fast Lane Plan: Jan 2027 to Jan 2029

**Target:** MTS / AI Research Scientist level in 2 years. About 15 hours/week, on top of the Slow Spiral's 15-minute daily floor.

**Every week has 5 parts:**

- **Q&A (X.2):** about 3 sessions with Claude. One question at a time, graded, gaps logged in `Notes/`.
- **Formal (X.1):** one real course, book or paper for the week's topic.
- **Build (X.3):** write it from scratch and get it running. Mostly on the Mac with MLX or PyTorch. Kernel and distributed weeks use a rented cloud GPU.
- **Spaced review:** at least 1 in 3 Q&A questions tests older ideas, not just this week's, using the box schedule in [REVIEW.md](REVIEW.md). Each Sunday check-in ends with a 3-question cumulative quiz, and every quarter ends with a full cumulative quiz.
- **Slow Spiral:** the 15-minute daily floor, plus about 1 in 5 Q&A questions drawn from the current xlsx rows (see [tracks/README.md](../tracks/README.md)).

**Research craft (Pillar 17)** runs every quarter: one short write-up of what I built and found, kept in `Notes/17-research-craft.md`.

**Gate rule (how to move ahead of schedule):** a week counts as done, and the next week can start early, only when (1) the week's build runs, and (2) the week's Q&A grades average 8/10 or higher. If the average is below 8, do one re-check question on the weak spot first. Review questions don't count toward the gate: they move ideas between boxes in REVIEW.md. Q1 can shrink to about 8 weeks this way. Later pillars with heavy builds (kernels, distributed training, RL, papers) take the time they take.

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

**Deep Learning lineage:** every idea from ancient matrices to GPT-3 (86 in all) is mapped to the week that teaches it in [LINEAGE.md](LINEAGE.md). An idea is ticked off only after a graded Q&A on it.

**Tools track:** each quarter also learns its industry tools, by hand first and then with the real tool, as mapped in [TOOLS.md](TOOLS.md) (for example QLoRA with Unsloth in Q4, vLLM in Q3).

## 8 quarters

| Quarter | Dates | Pillars | Main build |
|---|---|---|---|
| **Q1** | Jan 4 to Apr 11, 2027 | 1, 2, 3 (part 1) | micrograd, an MLP language model, a tiny GPT, all by hand |
| **Q2** | Apr 12 to Jul 11, 2027 | 3 (part 2), 4, 5 | Train a small GPT on the Mac (MLX). Run a mini scaling sweep and plot the loss curves. Run the Paper #2 experiments on these models. Read the pretraining lineage: ELMo, GPT-1, BERT, T5, GPT-2, scaling laws, GPT-3. |
| **Q3** | Jul 12 to Oct 10, 2027 | 6, 7, 8 | Triton kernels (softmax, matmul, FlashAttention) on a rented GPU. FSDP across 2 GPUs. Add a KV cache and speculative decoding to my tiny GPT. |
| **Q4** | Oct 11, 2027 to Jan 9, 2028 | 9, 10 | SFT, DPO and GRPO on a small open model. Start Paper #3 experiments. |
| **Q5** | Jan 10 to Apr 9, 2028 | 11, 12 | Build a small RL environment for an agent. Run an ML-engineering agent on a few MLE-bench Lite tasks and study where it fails. A test-time-training experiment that links back to Paper #1. |
| **Q6** | Apr 10 to Jul 9, 2028 | 14, 15 | Train a sparse autoencoder on my own small model. Build one new eval, reported with proper error bars. |
| **Q7** | Jul 10 to Oct 8, 2028 | 16, 13 | Replicate one Anthropic alignment or interpretability result. Draft and submit Paper #3. |
| **Q8** | Oct 9, 2028 to Jan 7, 2029 | Review all | Close the biggest gaps. Portfolio: GitHub, 3 papers of my own, any group-paper coauthorships, 1 replication. Apply. |

Later quarters get a week-by-week plan when they start, shaped by the grades so far.

**Timeline reset (2026-12-28):** the plan restarts on Monday, Jan 4, 2027, with Week 1's unfinished items first. Every date in this file is current. Earlier moves: one week later on 2026-12-14, and Q1 grew from 12 to 14 weeks on 2026-12-15. The finish line is now early Jan 2029. The gate rule can still win time back.

## Papers track

| Paper | What | When |
|---|---|---|
| **#1 (done)** | *Representation Stability in a Minimal Continual Learning Agent*, arXiv [2602.19655](https://arxiv.org/abs/2602.19655), Feb 2026 | Done |
| **#2** | The follow-up to Paper #1. Working idea: take Paper #1's stability metric (cosine similarity between successive normalized states) from a minimal agent into a real small transformer. Question: when a small model learns new topics one after another, does representation drift, measured layer by layer, predict what it forgets? | Jan to early Apr 2027 (Q1): scope it and read related work, ending with a 1-page proposal. Mid Apr to early Jul 2027 (Q2): experiments on the Mac (MLX, models under 1B), alongside the Q2 builds. Jul 2027: write-up, arXiv, and a workshop submission. |
| **#3** | Built from the Q4 post-training experiments | Experiments in Q4 (Oct 2027 to Jan 2028). Draft and submit in Q7 (Jul to Oct 2028). |
| **Group papers** | Open, collaborative benchmark papers where every accepted contribution earns coauthorship (past examples: BIG-bench, Humanity's Last Exam). | Check for open calls once a month. Contribute where my AI-history and education angle gives an edge. |

**Scholarly rules for every paper:**

- **Self-citation:** cite my own papers only where the new paper builds on them directly. Paper #2 cites Paper #1 as its baseline. Usually 1 to 2 self-citations per paper, never more just to raise counts.
- **Authorship:** only join an author list with a real, substantial contribution I can stand behind and explain.
- **AI tools:** disclose how they were used. They are never listed as authors.

## Q1 week by week (Jan 4 to Apr 11, 2027)

| Week | Starts | Pillar | Topic | Build |
|---|---|---|---|---|
| 1 | Jan 4 | 1 Math | Vectors, dot products, matrix multiply, shapes. Finish what's left: Q9, the Q10 gate re-check, 3Blue1Brown chapters 1 to 4 | Matrix multiply from scratch in NumPy |
| 2 | Jan 11 | 1 Math | Eigenvectors, SVD, projections, Cauchy-Schwarz. Application: Latent Semantic Analysis | Compress an image with SVD, then make LSA word vectors from a small text set |
| 3 | Jan 18 | 1 Math | Probability: distributions, expectation, Bayes, Markov chains and n-gram models, entropy, KL, cross-entropy, softmax and temperature, prediction as compression | Code entropy, KL and cross-entropy, and check them against PyTorch. Build a bigram character model |
| 4 | Jan 25 | 1 Math | Calculus: derivatives, chain rule, gradients, Jacobians, least squares | Check one gradient by hand and by finite differences |
| 5 | Feb 1 | 2 Learning basics | McCulloch-Pitts neuron, perceptron and its learning rule, XOR, MLPs, activations (sigmoid, tanh, ReLU), universal approximation, loss, backprop and reverse-mode autodiff | Build micrograd. Show a perceptron failing on XOR, then an MLP solving it |
| 6 | Feb 8 | 2 Learning basics | Optimizers: gradient descent, SGD and mini-batches, momentum, Adam, AdamW. Learning-rate schedules and warmup. Initialization (Xavier, He). Gradient clipping | Code Adam by hand and compare it with SGD |
| 7 | Feb 15 | 2 Learning basics | Overfitting, regularization (weight decay, dropout, early stopping, label smoothing), bias-variance, double descent, train/val split, batch norm and layer norm, SVMs and kernels, Bengio's 2003 neural language model | MLP language model on names (makemore style, which is Bengio 2003) |
| 8 | Feb 22 | 3 Before Transformers | CNNs (Neocognitron, LeNet, AlexNet) and ResNets (where residual connections come from) | Small CNN on MNIST, with and without residuals |
| 9 | Mar 1 | 3 Before Transformers | Energy-based models and the 2006 revival: Hebbian learning, Hopfield networks, Boltzmann machines, RBMs, contrastive divergence, deep belief nets, greedy layer-wise pretraining, autoencoders | RBM on MNIST trained with contrastive divergence (CD-1) |
| 10 | Mar 8 | 3 Before Transformers | Word vectors: distributional hypothesis, Collobert and Weston, word2vec (skip-gram, CBOW, negative sampling), GloVe | Skip-gram from scratch, tested with king minus man plus woman |
| 11 | Mar 15 | 3 Before Transformers | RNNs, backprop through time, vanishing and exploding gradients, LSTM, GRU, seq2seq, Bahdanau and Luong attention, memory networks and Neural Turing Machines, early self-attention | Character-level RNN, then swap in an LSTM |
| 12 | Mar 22 | 3 Before Transformers | VAEs, GANs, diffusion basics | Tiny diffusion model on 2D points |
| 13 | Mar 29 | 3 Transformers | Tokenization (BPE), embeddings and weight tying, positional encodings (sinusoidal and RoPE), Q, K, V, scaling by √d, causal mask, multi-head, LayerNorm, residual stream, MLP block, quadratic cost, why Transformers won. Includes a step-by-step visual walkthrough of everything inside a transformer | Tiny GPT from scratch |
| 14 | Apr 5 | 17 Research craft | Q1 review quiz (covering every Q1 row of LINEAGE.md) and write-up | Q1 write-up in `Notes/17-research-craft.md` |

**Q1 resources:** 3Blue1Brown's Essence of Linear Algebra and Calculus series, *Mathematics for Machine Learning* (Deisenroth, Faisal, Ong), Karpathy's *Neural Networks: Zero to Hero*.
