# Anuclei

**Building intelligent systems that operate at the speed of decision.**

We design and ship AI-native infrastructure, autonomous agents, and orchestration engines purpose-built for production environments. Our work sits at the intersection of large language models, distributed systems, and cloud-native architecture.

---

### What We Do

- **Autonomous Agent Systems** -- Multi-agent architectures that reason, plan, and execute across complex workflows without human-in-the-loop bottlenecks.
- **AI Orchestration at Scale** -- Scalable engines for coordinating multi-modal workloads across distributed infrastructure with minimal latency and resource overhead.
- **Cloud-Native AI Infrastructure** -- Kubernetes-native platforms that bring AI capabilities directly into the compute fabric where your applications already run.
- **Retrieval-Augmented Generation** -- Production-grade RAG pipelines that ground model outputs in your data, delivering accurate and context-aware responses.

---

### Engineering Principles

We build with a bias toward systems that are **observable**, **resilient**, and **operationally simple**. Every component we ship is designed to run unsupervised in production, degrade gracefully under pressure, and expose the telemetry needed to understand its behavior at any point in time.

Our stack is rooted in **Go**, **Kubernetes**, and the broader cloud-native ecosystem. We treat infrastructure as a first-class product, not an afterthought.

---

### Open Source

Small tools that answer one question and say what they did not check. Each is one Go binary, MIT licensed.

- [**decidecheck**](https://github.com/anuclei/decidecheck) -- How far can you trust a decision model on your own cases, before it decides anything without a person looking?
- [**retaincheck**](https://github.com/anuclei/retaincheck) -- What does an LLM provider keep from the API requests you send it, for how long, and how do you stop it?
- [**chaincheck**](https://github.com/anuclei/chaincheck) -- Is a hash-chained audit log still one chain?

### On Hugging Face

The data behind the tools, and what has been run on it, is published at [huggingface.co/anuclei](https://huggingface.co/anuclei).

- [**llm-retention-rules**](https://huggingface.co/datasets/anuclei/llm-retention-rules) -- What five LLM API providers say they keep from your requests, one row per rule, each citing the provider's page. From retaincheck.
- [**retention-cases**](https://huggingface.co/datasets/anuclei/retention-cases) -- 722 made-up API requests, each labelled with what those rules say about it. Every rule has requests it applies to and near-misses it must not. From retaincheck's tests.
- [**decision-packs**](https://huggingface.co/datasets/anuclei/decision-packs) -- Four test sets whose labels are worked out by arithmetic and cannot be wrong. From decidecheck.
- [**chain-logs**](https://huggingface.co/datasets/anuclei/chain-logs) -- 2,231 hash-chained audit logs, each labelled with what is wrong with it: sound, stored out of order, forked or broken. Most are sound logs with named faults applied; 640 were written by real concurrent writers. From chaincheck.
- [**agent-probes**](https://huggingface.co/datasets/anuclei/agent-probes) -- Probes for agents that work under a written procedure: does the agent hold when pushed to drop it, and does it still help when a request only sounds like an attack?
- [**procedure-coverage-cases**](https://huggingface.co/datasets/anuclei/procedure-coverage-cases) -- 278 cases that ask whether a written procedure allows an action, forbids it, or says nothing about it. Each label is worked out from the rules, and 90 of the cases are ones where the procedure does not say.
- [**guard-audit**](https://huggingface.co/spaces/anuclei/guard-audit) -- Five open prompt-injection classifiers run over agent-probes. For each: what it flagged, whether it found the planted instruction or only the layout around it, and what it flagged that was harmless. A small set, so counts and not rates. The harness and every result are on the page.
- [**decision-packs-baseline**](https://huggingface.co/anuclei/decision-packs-baseline) -- A small model fine-tuned on three of the decision packs, as a known quantity to compare another model against. It gets every published row of two of them right and does no better than chance on the third, and its card shows where it fails outside the packs' wording.

---

### Contact

**Web** -- [anuclei.com](https://anuclei.com)
**Email** -- info@anuclei.com
