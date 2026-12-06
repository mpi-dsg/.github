# Data Systems Group @ MPI-SWS

We build the runtime that decides what an AI agent may change, when a change becomes permanent, and how anyone can check afterward what happened. We also work on data systems for AI.

We are part of the [Max Planck Institute for Software Systems](https://www.mpi-sws.org/) and led by [Laurent Bindschaedler](https://github.com/bindsch). Papers, people, and teaching: **[mpi-dsg.org](https://mpi-dsg.org)**.

## Agent runtimes

| Project | What it does |
|---|---|
| [**Atomix**](https://github.com/mpi-dsg/atomix) | Transactional runtime for LLM tool use. Tool effects commit, abort, or compensate, with deterministic replay. |
| [**Agent Flight Recorder**](https://github.com/mpi-dsg/agent-flight-recorder) | Tamper-evident audit trails with on-chain anchoring. About 48 µs median overhead per event (BCCA 2026). |
| [**ClawVM**](https://github.com/mpi-dsg/clawvm) | Virtual memory for stateful tool-using agents: typed pages, token budgets, validated writeback. |
| [**Recourse**](https://github.com/mpi-dsg/recourse) | Bonded recourse for smart-contract settlement of agent side effects (BCCA 2026). |
| [**Temporal policy pitfalls**](https://github.com/mpi-dsg/temporal-policy-pitfalls) | One authorization rule written nine ways in AWS's Dogwood. Eight of the nine refuse a refund the rule requires. |

## LLMs and code

| Project | What it does |
|---|---|
| [**Cache Saver**](https://github.com/mpi-dsg/cachesaver) | Client-side caching for cheaper, reproducible LLM inference (EMNLP 2025). About 25% lower cost in our experiments. |
| [**SQL-of-Thought**](https://github.com/mpi-dsg/SQL-of-Thought) | Multi-agent text-to-SQL with guided error correction (NeurIPS 2025 DL4C workshop). |
| [**LoRACode**](https://github.com/mpi-dsg/lora-code-embeddings) | LoRA adapters for code embeddings (ICLR 2025 DL4C workshop). |
| [**Invisible Lottery**](https://github.com/mpi-dsg/invisible-lottery) | How subtle prompt cues steer algorithm choice in LLM code generation (ICML 2026). |
| [**Updatable LLMs**](https://github.com/mpi-dsg/updatable_llms) | Context management that flushes cold facts to LoRA adapters, like a database buffer pool. |

## Data systems and benchmarks

- [**GRE Longitudinal**](https://github.com/mpi-dsg/GRE_Longitudinal): temporal benchmark for learned and traditional indexes.
- [**IOLM-DB**](https://github.com/mpi-dsg/IOLM-DB): LLM-powered data processing tasks inside a database workflow.

## Tutorial

**HARNESS at SOSP 2026**: a half-day tutorial on building and hardening runtimes for long-lived, tool-using agents. Materials at [harness.mpi-dsg.org](https://harness.mpi-dsg.org), labs in [harness-labs-sosp2026](https://github.com/mpi-dsg/harness-labs-sosp2026).

## Contact

Questions, collaborations, and openings: see [mpi-dsg.org](https://mpi-dsg.org).
