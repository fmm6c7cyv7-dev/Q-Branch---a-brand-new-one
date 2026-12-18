# Q Branch — Roadmap

## Phase 0 — Establish the laboratory
**Objective:** Own repository, working rules, status, research workflow and clear isolation.
**Exit criteria:** Documentation on main, initial research issues opened, no connection to existing systems.

## Phase 1 — Evidence and feasibility
**Objective:** Independently assess candidate local model runtimes and agent frameworks.
**Deliverables:** Source audit; license/provenance checks; hardware feature and memory estimates; realistic use cases; comparison against well-supported inference options.
**Exit criteria:** Written recommendation with open risks, measurable acceptance criteria and estimated resource demands.

## Phase 2 — Host selection (owner approval gate)
**Objective:** Choose between available hardware, future hardware or no deployment.
**Deliverables:** Non-sensitive hardware compatibility summary; security isolation plan; rollback plan; test budget.
**Gate:** Explicit host-level permission required.

## Phase 3 — Bounded offline prototype (separate approval gate)
**Objective:** Run one controlled model and, optionally, one non-privileged agent.
**Constraints:** No cross-project credentials, no unattended actions, no billable APIs.
**Measurements:** Tokens/sec, first-token latency, peak RSS/swap, CPU temperature, power where available, accuracy on fixed tasks.

## Phase 4 — Decide, do not assume
Compare outcomes with baseline and decide whether to retain, change hardware, try another runtime or stop.

**Not planned:** Automatic integration with existing agent platforms or production deployment.
