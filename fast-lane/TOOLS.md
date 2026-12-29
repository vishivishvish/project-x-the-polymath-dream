# Tools Track

Concepts teach you how things work. Tools teach you the constraints: what fits in memory, what's slow, how real models are packaged and served. So each tool below is learned in the quarter that teaches its concept.

**Rule: by hand first, then with the real tool.** Build the idea from scratch, then do the same job with the industry tool, and write down in that pillar's note what the tool's constraints taught you (memory, speed, defaults, failure modes).

**Status key:** **Used** means a build has used it and the lessons are logged. **Open** means not yet.

| # | Tool | What it is | Quarter | By-hand twin (build this first) | Status |
|---|---|---|---|---|---|
| 1 | NumPy | Arrays and matrix math in Python | Q1 | Matrix multiply with plain loops | Open |
| 2 | PyTorch | Tensors, autograd, training loops | Q1 | micrograd (autograd by hand) | Open |
| 3 | MLX | Apple's array framework for training on the Mac | Q1 to Q2 | The same tiny GPT in PyTorch | Open |
| 4 | Jupyter and Google Colab | Notebooks for quick experiments | Q1 | Plain Python scripts | Open |
| 5 | Git and GitHub | Version control for every build | Q1 (all year) | None | Used |
| 6 | Hugging Face Transformers | Load, run and fine-tune open models | Q2 | Tiny GPT from scratch | Open |
| 7 | Hugging Face Tokenizers | Fast BPE and other tokenizers | Q2 | BPE tokenizer by hand (Week 13) | Open |
| 8 | Hugging Face Datasets and Hub | Getting, streaming and sharing data and models | Q2 | Loading text files by hand | Open |
| 9 | Weights and Biases | Experiment tracking and loss curves | Q2 | Logging losses to a CSV and plotting them | Open |
| 10 | Triton | Writing GPU kernels in Python | Q3 | Softmax and matmul in NumPy | Open |
| 11 | CUDA and the PyTorch profiler | Seeing where GPU time actually goes | Q3 | Timing code by hand | Open |
| 12 | PyTorch FSDP | Splitting training across GPUs | Q3 | Training on one device | Open |
| 13 | vLLM | Fast model serving with a paged KV cache and batching | Q3 | KV cache added to the tiny GPT | Open |
| 14 | PEFT (LoRA) | Fine-tuning small adapter matrices instead of the whole model | Q4 | LoRA layer by hand in PyTorch | Open |
| 15 | bitsandbytes (QLoRA) | 4-bit quantized models for fine-tuning on one GPU | Q4 | Quantize a weight matrix to 4 bits by hand | Open |
| 16 | Unsloth | Faster, lower-memory LoRA and QLoRA fine-tuning | Q4 | The same run with plain PEFT | Open |
| 17 | TRL | Library for SFT, DPO and GRPO training | Q4 | DPO loss written by hand | Open |
| 18 | MLE-bench Lite | Benchmark of ML-engineering tasks for agents | Q5 | A tiny agent loop by hand | Open |
| 19 | TransformerLens and SAELens | Tools for looking inside models | Q6 | Sparse autoencoder by hand | Open |
| 20 | Inspect and lm-evaluation-harness | Frameworks for running evals | Q6 | An eval script with error bars by hand | Open |
| 21 | ElevenLabs | Voice generation and voice agents (multimodal breadth) | Q6 | Reading one speech model paper | Open |
| 22 | Claude Code | Coding agent used across every build | All year | None | Used |
| 23 | KNIME | Drag-and-drop workflows for data prep and classical ML | Q2 | The same pipeline in pandas and scikit-learn | Open |
| 24 | AWS AI stack (Bedrock, SageMaker, AgentCore) | Calling, fine-tuning, serving and hosting models and agents on AWS | Q3 | Serve the tiny GPT from your own FastAPI server | Open |
| 25 | Azure AI stack (Azure OpenAI, AI Foundry, Azure ML) | The same jobs on Microsoft's cloud | Q3 | The same tiny GPT server, then compare it with Azure's | Open |
| 26 | n8n | Visual workflow builder for agents, tool calls and app automations | Q5 | A tiny agent loop with tool calls in plain Python | Open |

**Cloud and workflow tools are in on purpose (2026-12-29):** n8n, KNIME, AWS and Azure were first kept out (see [stress test C](Stress%20Tests/stress-test-2026-12-c.md)). Vish reversed that: real AI work runs on these tools, so their limits are worth learning too. The rule still holds: build the idea by hand first.
