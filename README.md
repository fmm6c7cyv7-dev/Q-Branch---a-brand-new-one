# Q Branch — A Brand New One

> Independent laboratory for local AI, experimental agents, and hardware research.

**Status:** Initiated · Research phase · No running agent · No connected server  
**Established:** 2026-12-18  
**Budget:** SEK 0 additional spend without explicit owner approval

## Mission

Investigate, prototype, and evaluate local-first AI and autonomous agents that can run with predictable resource use, strong isolation, and minimal dependency on paid cloud services.

Q Branch is a **standalone experimental project**. It is not a subsidiary, worker, fallback, or deployment target of any existing agent organization.

## Areas of exploration

- Local language models and inference engines, including Dynamic Engram Engine.
- Small, auditable, single-purpose agents.
- Reproducible benchmarks: output quality, latency, throughput, memory, power and operating cost.
- Compatibility with existing or future hardware **only after a separate installation decision**.
- Offline-by-default workflows and durable local knowledge.

## Non-goals (initial phase)

- Production automation, continuous background activity, or running agents.
- Modifying or accessing other agent organizations, their code, secrets, databases, queues, or services.
- Installation on any existing server, even for a test.
- Purchasing hardware or using billable inference APIs.
- Accepting social-media performance claims as independently verified benchmarks.

## Operating principles

1. **Isolation first.** Separate repository, decisions, configurations, credentials, data, and runtime.
2. **No side effects by default.** Research and offline design before any installation.
3. **Evidence over hype.** Document sources, reproduction steps, actual measurements, and limitations.
4. **Zero unapproved cost.** No new subscriptions, paid APIs, cloud resources, or hardware purchases.
5. **Explicit hardware gate.** Host selection and permission are prerequisites to execution.
6. **Minimal surface.** Prefer simple, reversible prototypes over orchestration frameworks.
7. **Human control.** The owner approves hardware use, network exposure, credentials, and irreversible changes.

## Start here

- [AGENTS.md](AGENTS.md) — rules for any human or AI contributor
- [STATUS.md](STATUS.md) — confirmed project state and next steps
- [ROADMAP.md](ROADMAP.md) — phased delivery and decision gates
- [RESEARCH.md](RESEARCH.md) — research and benchmark methodology

Work is proposed through this repository's GitHub Issues and delivered through isolated branches and pull requests. `main` is the accepted baseline; no automated production deployment is configured.
