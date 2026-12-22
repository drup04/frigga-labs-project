# PRD — Task-to-Impact Plan

## Document status

Priority: P0  
Target: Beta  
Owner: Code0 Product

This PRD is a proposal based on public product documentation and attached assessment material. It is not implementation documentation for a public source repository.

## Problem

Developers and coding agents begin implementation with incomplete scope. They search files and symbols sequentially, may miss tests or configuration, and lack an editable artifact that separates evidence from assumptions.

## Objectives

| Objective | Measure | Target |
|---|---|---|
| Reduce task-to-plan time | Median minutes from task input to approval | 40% faster than baseline |
| Improve affected-area accuracy | Human-rated precision/recall against reviewed plans | At least 85% precision and 75% recall |
| Make uncertainty legible | Share of plans with assumptions or coverage gaps labeled | 100% |
| Convert planning to implementation | Share of approved plans handed to an agent or saved | At least 50% |

## Personas

### New repository developer

Needs a task-specific map of affected modules and tests without a generic architecture summary.

### Senior maintainer

Needs evidence and assumptions surfaced so scope can be approved quickly.

### Agent operator

Needs a validated context packet so the agent edits the intended files in the correct order.

## User stories

- As a new developer, I want affected modules and tests identified so I can avoid guessing.
- As a maintainer, I want assumptions and evidence visible so I can approve scope quickly.
- As an agent operator, I want a validated context packet and explicit scope approval.
- As a reviewer, I want to distinguish committed, working-tree and inferred findings.
- As a developer, I want coverage gaps and excluded areas to be explicit.

## Functional requirements

| ID | Requirement | Priority | Acceptance signal |
|---|---|---|---|
| FR-1 | Enter a natural-language task or select a PR/issue | Must | Creates a reviewable planning session |
| FR-2 | Retrieve relevant symbols, references, files, dependencies, tests, docs and working-tree changes | Must | Coverage summary shows repository and local-source counts |
| FR-3 | Plan scope, affected areas, implementation steps, test strategy, risks, assumptions and excluded areas | Must | Every section is present and editable |
| FR-4 | Link every recommendation to source or a clear no-source-found label | Must | Unsupported recommendations are not presented as fact |
| FR-5 | Add, remove, merge or reorder files and steps | Must | Edits persist and appear in export/handoff |
| FR-6 | Distinguish committed-index and working-tree contributions | Must | Badges identify source type |
| FR-7 | Approve, hand to an agent or save/export the plan | Must | Handoff payload is reproducible |
| FR-8 | Mark evidence verified or disputed | Should | Status persists in the planning session |
| FR-9 | Explain inclusion/exclusion of a file or test | Should | Ranking explanation is available |
| FR-10 | Refresh after branch or working-tree changes | Could | Stale indicator appears and refresh reruns retrieval |

## Non-functional requirements

- P75 plan generation no greater than 30 seconds for repositories up to 100k indexed files.
- Show incremental progress for retrieval and planning.
- Source retrieval must follow existing local-first and team-index privacy policies.
- Partial index/provider failures preserve retrieved evidence and label incomplete results.
- Store snapshot, branch, commit and working-tree metadata.
- WCAG AA keyboard, screen-reader and contrast support.
- Agent handoff requires explicit approval.
- Support at least 10 concurrent plan generations per team in beta.

## User journey

```mermaid
journey
  title Task-to-impact plan
  section Start
    Choose repository and task: 5: Developer
  section Clarify
    Review goal and constraints: 4: Developer
  section Discover
    Inspect graph references tests and diffs: 4: Developer
  section Review
    Edit scope assumptions and steps: 5: Developer
  section Approve
    Export or hand off: 5: Developer
```

## System workflow

```mermaid
flowchart TD
  A[Task and repository context] --> B[Retrieve symbols references tests and diffs]
  B --> C[Rank and cluster evidence]
  C --> D[Generate editable plan]
  D --> E{Index complete and evidence sufficient?}
  E -->|No| F[Label gaps assumptions and partial evidence]
  F --> G[User adds paths or refreshes]
  G --> B
  E -->|Yes| H[User reviews scope]
  H --> I{Approve?}
  I -->|Revise| D
  I -->|Reject| J[No implementation action]
  I -->|Approve| K[Save export or hand to agent]
```

## Stale-context alternate flow

```mermaid
flowchart LR
  A[Plan saved] --> B[Branch or files change]
  B --> C[Stale indicator shown]
  C --> D[User refreshes evidence]
  D --> E[Review differences]
  E --> F[Approve refreshed scope or keep old plan]
```

## Text wireframes

### New task

```text
+--------------------------------------------------------------+
| Repository: [Select repository]                              |
| Describe change: [                                        ] |
| Constraints:     [                                        ] |
|                              [Generate plan]                |
+--------------------------------------------------------------+
```

### Review plan

```text
+--------------------------------------------------------------+
| Scope / Evidence                 Implementation Plan         |
| Committed snapshot: [label]      1. Change affected module   |
| Working tree: [label]            2. Update parser setup      |
| Coverage: [count] sources        3. Add/adjust tests         |
|                                  4. Update docs             |
|                                                                  |
| Assumptions: [editable]          Risks: [editable]            |
| Excluded: [editable]                                    [Save] |
| [Add step] [Verify evidence]             [Approve & hand off]|
+--------------------------------------------------------------+
```

### Approve and hand off

```text
+--------------------------------------------------------------+
| 4 steps · 2 assumptions · 1 unresolved gap                   |
| [x] I reviewed the scope and assumptions                     |
| [Send to agent] [Save] [Export] [Back to edit]               |
+--------------------------------------------------------------+
```

## Implementation milestones

### Milestone 1 — Evidence foundation

- Snapshot repository, branch, commit and working-tree metadata.
- Retrieve symbols, references, tests and dependencies.
- Render source/no-source labels.

### Milestone 2 — Editable plan

- Cluster findings into affected areas and ordered steps.
- Add scope, assumptions, risks and exclusions.
- Support add/remove/merge/reorder operations.

### Milestone 3 — Verification and staleness

- Add verified/disputed evidence state.
- Detect branch/worktree changes and stale plans.
- Explain inclusion/exclusion reasons.

### Milestone 4 — Approval and handoff

- Require explicit plan approval.
- Create reproducible save/export/agent payload.
- Prevent execution until handoff approval.

### Milestone 5 — Beta measurement

- Measure plan time, precision/recall and approval conversion.
- Run provider/index partial-failure tests.
- Add accessibility and concurrency validation.

## Success metrics

- Median task-to-approval time.
- Human-rated precision and recall.
- Percentage of plans with explicit assumptions or gaps.
- Approved-plan export/handoff conversion.
- Evidence open/verified/disputed rate.
- Stale-plan refresh completion rate.

## Acceptance criteria

- AC-1: A natural-language task creates a reviewable plan.
- AC-2: The plan includes scope, steps, tests, risks, assumptions and exclusions.
- AC-3: Every recommendation has source or no-source-found status.
- AC-4: Files and steps remain editable and survive export.
- AC-5: Committed and working-tree evidence are visually separated.
- AC-6: No agent execution occurs before explicit approval.
- AC-7: Partial or stale evidence is labeled; the user can refresh.
- AC-8: Handoff includes scope and assumptions reproducibly.
- AC-9: Keyboard and screen-reader operation meets the stated accessibility requirement.
