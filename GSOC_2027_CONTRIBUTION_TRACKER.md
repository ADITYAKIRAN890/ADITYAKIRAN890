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

## Project shortlist — research stage only

| Project | Why it matches | Current decision |
|---|---|---|
| OpenVINO | Strong AI/ML and inference-engine fit; Python + C++ opportunity | Monitor for a fresh, unclaimed, reproducible issue. Do not take issue #39340 without checking its active state and maintainers' direction. |
| OpenMS | C++/Python, scientific computing, file formats, tests and CI | Secondary learning track. Current candidate issues #10876 and #10785 have active discussion/claimed work; do not duplicate. |
| scikit-learn | Python, ML, testing, APIs, documentation | Monitor for a concrete unclaimed issue aligned with current skill level. |

## First 2-week plan

Dates are a proposed study cadence, not issue deadlines. Adjust around college exams and actual availability.

### Week 1 — 16 to 22 December 2026

- [ ] **16 Dec — Profile & baseline:** confirm profile README renders; record current pinned repos, repository descriptions, languages, and recent contribution baseline.
- [ ] **17 Dec — OpenVINO orientation:** clone/fork locally, read CONTRIBUTING.md, CONTRIBUTING_PR.md, AI_USAGE_POLICY.md; build a map of relevant Python/C++ components.
- [ ] **18 Dec — Issue triage:** inspect candidate issue history, comments, linked PRs, labels, reproducibility, and whether someone is already working on it. No coding until confirmed.
- [ ] **19 Dec — Reproduction practice:** build a minimal local reproducer for a confirmed bug or a project-approved test task. Record commands and outputs.
- [ ] **20 Dec — Testing practice:** identify the smallest relevant test target; run baseline tests and understand the failure/success signal.
- [ ] **21 Dec — Contribution proposal:** write a short technical plan with scope, files likely involved, tests, risks, and questions for maintainers.
- [ ] **22 Dec — Weekly review:** update the contribution log; decide continue / ask maintainer / reject candidate.

### Week 2 — 23 to 29 December 2026

- [ ] **23 Dec — Code reading:** trace the relevant implementation and existing tests; draw a small call-flow/data-flow note.
- [ ] **24 Dec — Test-first exercise:** write a failing regression test locally only after confirming the issue and expected behaviour.
- [ ] **25 Dec — Light review / rest:** read project style and inspect comparable merged PRs; no forced activity.
- [ ] **26 Dec — Minimal implementation:** implement the smallest change that addresses the confirmed root cause.
- [ ] **27 Dec — Validation:** run focused tests, lint/format checks, and regression cases; record exact results.
- [ ] **28 Dec — Self-review:** inspect diff for scope creep, compatibility, naming, error handling, and missing tests.
- [ ] **29 Dec — Maintainer-ready checkpoint:** ask for feedback or open a draft PR only if project rules allow and tests are meaningful; otherwise continue locally.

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
| 15 Dec 2026 | Planning | Profile README revised; issue candidates researched | Profile README commit | Await user availability and select a fresh issue |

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
