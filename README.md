# David Leiter

**Senior software engineer: agentic AI systems and platform architecture.**
C# / .NET · TypeScript / Angular · Python · Claude Code · MCP · LLM evals · RAG · Azure

Utah, fully remote since 2020 (full Eastern business hours from Mountain Time). I build production web platforms, and the agentic systems that help build them. My other repositories are private; this page summarizes what's in them.

## Agentic engineering

- **Spec-driven agent workflow.** Specs with numbered acceptance criteria, invariants and ADRs become agent-task cards on Kanban boards. A Claude director specifies and verifies; local LLM workers implement; a human approval gate sits in front of every card. Adopted by an AI engineering team.
- **Card runner (Python).** Dispatches cards to local models in isolated git worktrees, with lease-based claiming, 13 refusal guardrails, read-only protected tests and mutation checks. Tuned from run data: a preflight rejects broken checks before any model loads (one had wasted 8 attempts), prompts are capped at ~9,000 tokens, and a fast model runs first with escalation only on failure. 62 harness tests.
- **Agentic RAG over a knowledge base.** A 200+-note Open Knowledge Format (OKF) knowledge base with a frontmatter / tag / wikilink schema. Parallel read-only retrieval subagents (small, cheap models) return cited findings that the main agent verifies before it answers, under rules for least-privilege tool use and human approval.

## Data-driven local-AI research

| Study | Method | Result |
|---|---|---|
| Coding-agent benchmark | 85 tasks, 4 models (Qwen, Gemma, decision models); 45-task held-out set; exact McNemar tests; gate thresholds fixed before the out-of-sample run | Feeding test failures back raised first-try pass rates 64% → 80% and 42% → 67% |
| Coaching vs. specifying | Strong model coaching a local model step by step, against the local model alone | Coaching made it worse (80% → 72.5%), so agents get specs and checks, never instructions |
| Model cascade | Fast model → confidence gate → strong model, scored out of sample | Matched the strongest single model (31 vs 29 of 45) in 13% less time per task |
| Decision-model hardware | 13 configurations (0.4B–12B, bf16 to Q4) on GPU, iGPU, CPU and NPU; bootstrap AUROC CIs; energy from alternating idle/work phases | 0.08–21 s and 2.6–46 J per decision; two-tier design chosen (2B on GPU for speed, 12B on iGPU as the gate, AUROC 0.78 out of sample) |

## Platform work (highlights)

- Re-architected a document platform so the .docx file is the source of truth (C#, Aspose, generics).
- Benchmarked 4 MongoDB data models in 30-trial runs at 2k–100k documents: indexing cut lookups 54× (72 ms → 1.34 ms) and documents examined from 100,000 to 5.
- Built a fail-safe, human-in-the-loop handoff from an AI assistant to live support agents (Angular/NGXS state machine, SignalR, server-side .NET).

## Infrastructure

- **Home lab deployment:** 7 Docker Compose stacks (12 containers) on hardened Ubuntu Server: key-only SSH, UFW default-deny, UUID-mounted storage with a mergerfs pool. Migrated from CasaOS to Dockge so compose files run exactly as written.
- **Networking and domains:** a public service with no router port forwards. A self-hosted NetBird (WireGuard) reverse proxy on an Oracle Cloud VM terminates Let's Encrypt TLS and filters by country; DNS A and wildcard CNAME records route the domain to it; one-way mesh policies let the proxy reach a single home port. Admin interfaces are mesh-only.
- **Traffic isolation:** download services run behind a VPN container with a kill switch and port forwarding.
- **Least-privilege access for AI agents:** a diagnostic account with a forced-command SSH key, sudo limited to one script, server-side secret redaction that fails closed, and an audit log.

## Side projects

- **markweave:** design for a Markdown-native, language-neutral programming language (spec phase).
- **Obsidian and game-server plugins:** cross-board ordering for Obsidian Bases (11 tests); config-driven Hytale server plugins.

## Contact

[LinkedIn](https://www.linkedin.com/in/davidleiter/)
