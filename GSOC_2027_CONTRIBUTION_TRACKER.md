# GSoC 2027 Contribution Tracker

This is the working log for deliberate, reviewable open-source work. It is not a claim of GSoC selection, affiliation, assignment, or merged contributions.

## Candidate profile and contribution lanes

- Primary evidence: Python, AI/ML, deep learning, Flask/Streamlit, data analysis, C++, AWS fundamentals.
- Strongest project evidence: Brain Tumor Detection (CNN + HOG/SVM), BLIP Image-to-Text, Strategic Product Placement Analysis, multi-agent healthcare RAG.
- Growth areas to demonstrate: testing, C++ build systems, reading unfamiliar codebases, issue triage, small maintainable PRs, CI.

## Non-negotiable contribution rules

1. An issue is not selected just because it has a `good first issue` label.
2. Before coding: read the current issue, all comments, linked PRs, contribution guide, AI policy, and latest project state.
3. Do not claim an issue or open a PR until maintainers' expectations and availability are clear.
4. Reproduce the behaviour first. Record exact environment, command, expected result, actual result, and baseline.
5. Every code change must have a test or a clear explanation of why a test is not applicable.
6. Never submit AI-generated code you cannot explain line-by-line. Disclose AI assistance according to the project's policy.
7. A contribution counts as a meaningful portfolio outcome only when the work is real and documented. A merged PR is valuable, but a well-researched issue investigation or maintainer discussion is not a merged contribution.
8. Never fabricate benchmarks, tests, authorship, issue ownership, or acceptance.

## Primary target — Kubeflow ecosystem

The contribution target is now Kubeflow, not OpenVINO/OpenMS. Start with the Python SDK and Pipelines SDK because they connect directly to Python, ML workflows, APIs, and testing. Kubernetes concepts will be learned alongside the codebase.

| Repository | Focus | Current decision |
|---|---|---|
| [kubeflow/sdk](https://github.com/kubeflow/sdk) | Python SDK for AI workloads on Kubernetes; Trainer, Optimizer, Spark clients | Primary codebase for orientation and first contribution candidate. |
| [kubeflow/pipelines](https://github.com/kubeflow/pipelines) | KFP Python SDK, DSL, pipeline compilation and orchestration | Primary adjacent codebase; investigate small reproducible SDK bugs after checking ownership. |
| [kubeflow/trainer](https://github.com/kubeflow/trainer) | Distributed training on Kubernetes, controllers, APIs, E2E | Learn architecture after SDK basics; many tasks need Kubernetes/controller knowledge. |

### Live issue triage — 15 December 2026

- `kubeflow/sdk#1061` asks to add Python 3.12/3.13/3.14 to CI. It is open, but its issue description already contains a proposed change and successful test results on macOS; a second contributor has also posted Windows results. **Do not duplicate this task.**
- `kubeflow/pipelines#16504` reports invalid non-object JSON accepted by `kfp dsl compile`. It is open and reproducible, but the reporter has already posted that a preliminary fix and regression tests are ready locally and asked maintainers to assign it. **Do not claim or implement this issue unless the reporter/maintainers explicitly confirm it is available.**
- `kubeflow/pipelines#16505` reports integer precision loss beyond ±(2^53−1). It is open, but desired behaviour (error vs warning and scope) is awaiting maintainer clarification. **Do not implement until maintainers decide the expected behaviour.**

These are useful examples for learning issue triage, not assignments. We must re-check live status before selecting any task.

## First 2-week plan

Dates are a proposed study cadence, not issue deadlines. Adjust around college exams and actual availability.

### Week 1 — 16 to 22 December 2026

- [ ] **16 Dec — Kubeflow orientation:** read the Kubeflow community contributor guide and AI policy; understand project structure and communication channels.
- [ ] **17 Dec — SDK setup:** fork and clone `kubeflow/sdk`; read its CONTRIBUTING.md; install `uv` and pre-commit; inspect Makefile and `pyproject.toml`.
- [ ] **18 Dec — Baseline tests:** run `make install-dev`, `make verify`, and `make test-python` as appropriate; record exact results and environment.
- [ ] **19 Dec — SDK architecture:** trace TrainerClient, OptimizerClient and shared utilities; map key modules and tests.
- [ ] **20 Dec — Pipelines orientation:** read `kubeflow/pipelines` contribution guide and understand SDK/DSL package structure.
- [ ] **21 Dec — Issue triage:** refresh open issues and PRs; check comments, assignees, competing work, reproduction, and maintainer expectations. Do not code on a claimed/unclear issue.
- [ ] **22 Dec — Weekly review:** select one genuinely available, bounded issue or continue codebase study; write a technical plan.

### Week 2 — 23 to 29 December 2026

- [ ] **23 Dec — Reproduction:** create a minimal reproducer for the maintainer-approved issue and capture baseline output.
- [ ] **24 Dec — Tests:** locate the closest existing unit tests and define regression cases before implementation.
- [ ] **25 Dec — Light review / rest:** read comparable merged PRs and Kubeflow review conventions.
- [ ] **26 Dec — Minimal implementation:** implement only the confirmed behaviour in the smallest sensible scope.
- [ ] **27 Dec — Validation:** run focused tests, `make verify`, and broader tests if feasible; record exact output.
- [ ] **28 Dec — Self-review:** inspect diff, type handling, error messages, compatibility, documentation and test quality.
- [ ] **29 Dec — Maintainer-ready checkpoint:** request feedback or open a PR only after issue ownership/scope is clear and repository requirements are met.

## Issue selection checklist

A candidate can move to **Selected** only when all mandatory checks pass:

- [ ] Issue is still open and relevant to the default/current development branch.
- [ ] No open PR or active contributor is already solving the same scope.
- [ ] Reproduction or acceptance criteria are clear.
- [ ] The task fits current skills and available hardware/toolchain.
- [ ] Project contribution guide and AI policy are understood.
- [ ] Maintainer feedback is obtained when scope is ambiguous.
- [ ] A testable, bounded first milestone is identified.

## Contribution log

| Date | Repository / issue | Work performed | Evidence (commit, test log, discussion, PR) | Result / next action |
|---|---|---|---|---|
| 15 Dec 2026 | Planning | Profile focus aligned to Kubeflow; SDK/Pipelines issues triaged | [Profile README commit](https://github.com/ADITYAKIRAN890/ADITYAKIRAN890/commit/fe40381d77c48e2a313132df0d97bd4117d790d1) | Begin Kubeflow SDK environment setup; no upstream contribution claimed yet |

## Weekly review template

- Hours actually spent:
- Repository / issue:
- What I understood:
- What I changed:
- Commands/tests run and results:
- What failed or remains uncertain:
- Maintainer feedback:
- Next concrete task:
- Evidence links:

## How we will choose issues

The next issue recommendation must be checked live at the time of selection. I will provide:
1. exact repository and issue URL;
2. open/closed status, labels, last activity, comments and competing PR check;
3. why it matches the user's demonstrated stack;
4. prerequisite concepts and files to read;
5. a day-by-day task plan;
6. definition of done and tests to run;
7. a clear stop condition if the issue is claimed, stale, unclear, or outside scope.

**Important:** This tracker is a planning document. It does not automatically monitor GitHub or guarantee daily reminders. Each new session should refresh issue status before work begins.
