# Stress Test C: AI Engineering on Azure (Dec 2026)

**Question:** do Microsoft Foundry, Microsoft Agent Framework (the Microsoft Agent SDK) and Azure's AI stack belong in the Fast Lane?

**How it was run:** 3 targeted web searches (Microsoft's own pages, Anthropic's own job posts), checked against the 17 pillars in [PLAN.md](../PLAN.md).

**Verified column:** YES means the cited page's own text states the claim, checked from the text the search tool pulled from that page.

**Result: keep out of the Fast Lane. No plan changes.** These are tools for building apps *on top of* models. The Fast Lane is about understanding, training and studying the models themselves.

| Topic | What it is | Verdict | Why | Evidence | Verified |
|---|---|---|---|---|---|
| **Microsoft Foundry** | Azure's platform for picking, deploying and governing models, Claude and GPT included | Keep out | It's a place to *use* models, not a skill for building or studying them. Claude runs there, but Anthropic operates that inference. | [Claude in Microsoft Foundry GA (Microsoft)](https://azure.microsoft.com/blog/claude-in-microsoft-foundry-is-now-generally-available/) | YES |
| **Microsoft Agent Framework** | Microsoft's open-source SDK for building agents and multi-agent workflows | Keep out as a tool. Its ideas already sit in Pillar 11. | It's the successor to Semantic Kernel and AutoGen. The concepts that matter (tool calls, planning, memory, context compaction, workflows) are framework-agnostic and get learned in Pillar 11. | [Agent Framework overview (Microsoft Learn)](https://learn.microsoft.com/en-gb/agent-framework/overview/); [Semantic Kernel successor note](https://devblogs.microsoft.com/agent-framework/semantic-kernel-and-microsoft-agent-framework/) | YES |
| **Azure AI stack in general** | Cloud services for AI apps | Keep out of research pillars. Optional for the rented-GPU builds in Pillars 6 and 7. | Anthropic's research and infra job posts ask for general cloud skills (Kubernetes, containers, GCP or AWS), not Azure AI services. One sandboxing post names GCP first and says AWS or Azure is also valuable. The Cloud Inference team serves Claude across AWS, GCP and Azure. | [Research Engineer, Discovery](https://www.anthropic.com/careers/jobs/4669581008); [Infrastructure Engineer, Sandboxing](https://www.anthropic.com/careers/jobs/5030680008); [Cloud Inference](https://www.indexventures.com/startup-jobs/anthropic/staff-sr-software-engineer-cloud-inference-5/) | YES |

## Where these skills do belong

- **Work lane (Great Learning):** these are strong fits for applied AI engineering and FDE-style programs, where learners build production agents for companies.
- **Fast Lane, indirectly:** a rented Azure GPU is fine for the kernel and distributed-training builds in Q3, if that's the easiest cloud to get.

**Update (2026-12-29):** Vish overruled the keep-out. The Azure and AWS AI stacks, n8n and KNIME are now in the Tools Track ([TOOLS.md](../TOOLS.md), rows 23 to 26).
