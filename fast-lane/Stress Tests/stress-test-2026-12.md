# Stress Test: Is the Pillar List Complete? (Dec 2026)

**Question:** do the Fast Lane pillars cover what a frontier AI research scientist needs in 2026? What's missing, what folds in, and what stays out?

**How it was run (about 50 lookups):**

- **HF Daily Papers (curated by AK):** every weekday page from 2026-11-06 to 2026-12-04, 21 pages and about 1,060 papers. Each paper was tagged with one main topic, based on its title.
- **Web sweep:** 27 searches on 2026 frontier trends, Anthropic's research teams and job posts, and each candidate topic.

**Verified column:** YES means the cited page's own text states the claim. It was checked either by fetching the page or from the text the search tool pulled from that page.

## 1. What HF Daily Papers looked like (19 pages with full counts, 918 papers)

| Topic | Papers | Share |
|---|---|---|
| Agents and harnesses | 121 | 13% |
| Video and world models | 105 | 11% |
| Multimodal / VLMs | 98 | 11% |
| Evals and benchmarks | 97 | 11% |
| Robotics and embodied AI | 90 | 10% |
| RL and post-training | 50 | 5% |
| Inference, kernels, quantization, serving | 47 | 5% |
| Architecture | 40 | 4% |
| Diffusion | 38 | 4% |
| Safety and alignment | 31 | 3% |
| Pretraining, data, scaling | 24 | 3% |
| Interpretability | 22 | 2% |
| Continual learning and memory | 17 | 2% |
| Reasoning | 14 | 2% |
| Other (apps, 3D, domain models) | 124 | 14% |

**Pattern:** HF Daily Papers leans toward open, academic, and vision/robotics work. Frontier-lab priorities (interpretability, alignment, scaling, RL environments) show up less there, so the web sweep and Anthropic's own pages were used to balance it out.

**Repeated themes worth noting:** looped / recurrent-depth transformers (LoopTitan, Mixture-of-Loops, Loop Residuals, Loopback Transformer), hyper-connections, speculative decoding, KV-cache compression, weight-space programming, and agent harnesses.

## 2. Verdicts

### Add as new pillars

| Topic | Why | Evidence | Verified |
|---|---|---|---|
| **GPU programming and kernels** (CUDA, Triton, FlashAttention, profiling, FP8/FP4) | Triton is now the main way people write custom kernels. Low-precision training (FP8 now, FP4 next) depends on kernel work. | [Xe-Forge, arXiv 2605.26118](https://arxiv.org/pdf/2605.26118); [NVIDIA NVFP4 pretraining, arXiv 2509.25149](https://arxiv.org/html/2509.25149v2); HF 2026-11-24 "KernelShift", HF 2026-12-04 "TensorLean" | YES |
| **Distributed training** (DP, FSDP/ZeRO, tensor, pipeline, expert and context parallelism) | Every frontier model is trained across thousands of chips. This used to be hidden inside "Systems". | [Megatron parallelism guide](https://docs.nvidia.com/megatron/parallelism-guide) | YES |
| **Inference engineering** (KV cache, PagedAttention, batching, speculative decoding, quantization, serving) | Most LLM compute cost is spent at inference, not training. About 5% of HF papers were on this. | [DataCamp: How LLM inference works](https://www.datacamp.com/ro/tutorial/how-llm-inference-works); [vLLM PhD thesis, UC Berkeley 2026](https://escholarship.org/content/qt67d7q7df/qt67d7q7df.pdf); [SpecForge, arXiv 2603.18567](https://arxiv.org/html/2603.18567) | YES |
| **Continual learning and memory** (test-time training, memory layers, forgetting) | A live 2026 direction, and the closest match to my own Paper #1 and agent. | [In-Place TTT, ICLR 2026 oral, arXiv 2604.06169](https://arxiv.org/abs/2604.06169); [NVIDIA TTT-E2E blog](https://developer.nvidia.com/blog/reimagining-llm-memory-using-context-as-training-data-unlocks-models-that-learn-at-test-time) | YES |
| **Multimodal and world models** (breadth level) | About a third of HF papers were video, world models, multimodal or robotics. It's less central to Anthropic, so the target is breadth, not depth. | [WEF on world models](https://www.weforum.org/stories/artificial-intelligence/world-models-help-ai-navigate-physical-world/); [Agentic World Modeling survey, arXiv 2604.22748](https://arxiv.org/html/2604.22748) | YES |

### Fold into existing pillars

| Topic | Goes into | Evidence | Verified |
|---|---|---|---|
| Earlier deep learning (MLPs, CNNs, RNNs/LSTMs, seq2seq, ResNets, VAEs, GANs, diffusion) | Architecture: "Before Transformers" | Agreed in chat on 2026-12-06 | n/a |
| MoE, hybrid linear attention (Gated DeltaNet, Mamba), MLA, looped transformers, hyper-connections | Architecture: "Modern architectures" | [Arcee Trinity report, arXiv 2602.17004](https://arxiv.org/html/2602.17004v1); [Raschka: hybrid attention](https://sebastianraschka.com/llm-architecture-gallery/hybrid-attention/); [Ouro looped LMs, arXiv 2510.25741](https://arxiv.org/pdf/2510.25741) | YES |
| Diffusion language models | Architecture: "Modern architectures" | [Survey on Diffusion LMs, arXiv 2508.10875](https://arxiv.org/html/2508.10875v3) | YES |
| Synthetic data, data curation, data-bound scaling | Pretraining, renamed "Pretraining and data" | [FinePhrase study, arXiv 2604.13977](https://arxiv.org/html/2604.13977v1); [SynPro, arXiv 2605.17849](https://arxiv.org/html/2605.17849v1) | YES |
| RLVR, rubric rewards, on-policy distillation | Post-training | [Lightning OPD, arXiv 2604.13010](https://arxiv.org/pdf/2604.13010); [Anthropic Reward Models job](https://www.anthropic.com/careers/jobs/5024835008) | YES |
| Agent harnesses, computer-use agents, RL environments, deep-research agents | Reasoning and agents (plus RL fundamentals for environments) | HF 2026-12-02 "Freehand", "EnvOpt"; HF 2026-12-04 "DR Tulu 2" | YES |
| SAEs, transcoders, attribution graphs, probing, steering, model diffing | Interpretability | [Circuit tracing methods](https://transformer-circuits.pub/2025/attribution-graphs/methods.html); [Anthropic interpretability priorities update](https://transformer-circuits.pub/2026/priorities-update/) | YES |
| Reward hacking, emergent misalignment, CoT monitorability, AI control, scalable oversight | Alignment and safety | [Emergent misalignment from reward hacking, arXiv 2511.18397](https://arxiv.org/html/2511.18397v1); [OpenAI CoT monitorability, Nov 2026](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/); [UK AISI on AI control](https://www.aisi.gov.uk/blog/how-to-evaluate-control-measures-for-ai-agents) | YES |
| Time horizons, benchmark saturation, eval awareness | Evals | [METR Q4 2026 capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) | YES |
| AI-automated AI research | Research craft (use agents well) and Alignment (the risks) | [arXiv 2609.36054](https://arxiv.org/pdf/2609.36054); [Anthropic job: measuring recursive self-improvement](https://job-boards.greenhouse.io/anthropic/jobs/5370669008) | YES |

### Keep out of the Fast Lane

| Topic | Where it goes instead | Evidence | Verified |
|---|---|---|---|
| GraphRAG | Slow Spiral, Tier 2 (Graph Learning, LLM tech) | It's app-level retrieval, and studies find it often does worse than plain RAG: [arXiv 2506.05690](https://arxiv.org/abs/2506.05690v3) | YES |
| Robotics and VLA models | Slow Spiral, Tier 5 (Robotics) | 10% of HF papers, but not core to frontier LLM research | n/a |
| 3D, Gaussian splatting, video editing, domain apps | Skip | Applied areas, not core research skills | n/a |

## 3. Result: 17 pillars

1. Math
2. Learning basics
3. Architecture (Before Transformers, Transformers, Modern architectures)
4. Pretraining and data
5. Scaling laws
6. GPU programming and kernels **(new)**
7. Distributed training **(new)**
8. Inference engineering **(new)**
9. RL fundamentals
10. Post-training
11. Reasoning and agents
12. Continual learning and memory **(new)**
13. Multimodal and world models **(new, breadth level)**
14. Evals
15. Interpretability
16. Alignment and safety
17. Research craft (runs alongside every pillar)

**Hardware note:** CUDA and Triton need an NVIDIA GPU, which a Mac doesn't have. Pillars 6 and 7 need short rented cloud-GPU sessions. Everything else runs on a Mac with MLX (for example [nanochat-mlx](https://github.com/scasella/nanochat-mlx)).
