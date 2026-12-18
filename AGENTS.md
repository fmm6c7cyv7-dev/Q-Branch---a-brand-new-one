# Q Branch — Contributor and Agent Rules

Scope: **this repository only**. These rules also apply to AI assistants participating in research.

## Authority and isolation

- This repository is a new, independent research effort, **not integrated** with any other project or agent platform.
- Never inspect, clone, edit, deploy into, query, or connect to other private projects as part of Q Branch without a fresh, explicit authorization.
- No inherited configurations, private tokens, secrets, shared queues, databases, or credential mounts.
- Do not use any existing server as a test environment without a separate approved host selection and installation scope.
- Do not create unattended background jobs, webhooks, scheduled runners, automatic deployments or autonomous execution loops.
- Do not enable billable APIs, subscriptions, hardware procurement, or consumption with additional cost. Additional spend ceiling: SEK 0.
- No production actions or access to personal files as part of research by default.

## Workflow

1. Read README.md, STATUS.md, ROADMAP.md and the relevant GitHub Issue.
2. Separate sourced claims, assumptions, hypotheses and experimentally reproduced results.
3. Keep changes narrowly scoped to the issue and document reversible steps and failure cases.
4. Use a feature branch and a pull request; do not directly commit implementation to `main` after bootstrapping.
5. Run only the smallest relevant tests. Report commands and actual results; never invent PASS.
6. Update STATUS.md when a change is accepted. Never present unmerged work as installed.
7. Escalate only consequential permissions: host access, accounts, credentials, network exposure, installations, destructive actions, or spending.

## Experiment gate

Before code runs on any hardware, record: host identity, CPU features, RAM and available disk, supported runtime, baseline resource usage, security boundary, rollback procedure, exact tests, and explicit owner authorization. No host is approved as of 2026-12-18.

## Security / publication

- The repository may be public. Treat **everything committed as public** until its visibility is verified private.
- Do not store IP addresses, SSH aliases, access tokens, logs containing identifiers, private datasets or local host inventories in the repository.
- Avoid untrusted third-party install scripts. Verify repository ownership, license, dependencies and provenance before executing code.

## Done definition

A research task is done only when the evidence, findings, caveats, reproduction instructions, and an actionable decision are documented. Software tasks also require relevant verified tests.
