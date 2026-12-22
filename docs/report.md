# Code0 Product Experience Report

## Status

This report combines directly verified evidence, public package documentation, and the attached assessment PDFs. It does not claim that source-code exploration or UI testing succeeded when they did not.

## How Code0 is positioned

Code0 is positioned as a repository-scoped engineering workspace that combines repository history, a visual Git surface, code search, symbol and reference lookup, dependency context, plans/tasks, and agent orchestration. The public package readme and installed manifest confirm these product surfaces.

## Directly verified

- The public fork `https://github.com/drup04/frigga-labs-project` loads and contains the documentation commit.
- The public Code0 repository is documentation/listing material and explicitly says the extension source is not public.
- The installed package manifest declares Graph, Git Tree, Functions, Tasks, Chat, repository graph, add/reindex/remove repository, indexing status, update, and sign-in commands.
- The public package readme describes Files, Session Usage, Plans and Tasks, Graph, Functions, Git Tree, PR Reviewer, memory, skills, and agent modes.
- No API-key or credential text was visible on the loaded fork page.
- No Code0 UI screenshots were obtained because UI interaction was blocked by active chat input.
- No source build/test/trace result was independently obtained.

## Product experience — worked well

These worked-well points are supported by public package capabilities, not by a completed live UI test:

- Context-first repository chat: the product is designed to search local working state and team index context together.
- Working-tree distinction: the package describes committed indexed state separately from uncommitted local work.
- Agent delegation: the package describes specialist agents that investigate independently while the lead stays under the user's approval gate.
- Planning workflow: the package describes editable phases/tasks and approval before implementation.
- Development workflow awareness: the package describes test and CI context in code-understanding workflows.

## Friction hypotheses

These are hypotheses from the attached report and must be validated through telemetry and interviews:

| Friction | Developer consequence | Severity |
|---|---|---|
| No explicit first-run success state after indexing | Users cannot tell whether answers are complete or graph coverage is partial | High |
| Chat answers are not always persistent task objects | Investigations are scattered and must be reconstructed for handoff | High |
| No visible “what would change” preview | Developers infer blast radius manually | High |
| Sources and freshness are implicit | It is unclear whether claims come from index, working tree, tests or inference | High |
| Repository setup and account requirements | Activation friction may precede the first useful answer | Medium |

## Common challenges in large codebases

1. Finding entry points and public exports.
2. Tracing middleware, routes, handlers and downstream calls.
3. Understanding module boundaries and hidden dependencies.
4. Estimating blast radius before changing code.
5. Finding relevant tests and coverage gaps.
6. Separating committed index state from working-tree state.
7. Discovering package scripts and CI conventions.
8. Reconstructing historical intent.
9. Tracing changes across multiple repositories.
10. Preserving decisions and open questions across sessions.
11. Identifying framework-generated or callback-driven behavior.
12. Avoiding stale documentation and stale answers.

## Prioritised opportunities

| # | Opportunity | Problem / improvement | Impact | Priority | Code0 overlap |
|---|---|---|---|---|---|
| 1 | Task-to-impact plan | Converts a change request into affected files, tests, risks and ordered steps | Very high | P0 | Plans and Tasks overlap; task-to-impact evidence preview is unverified |
| 2 | Cited evidence panel | Separates sources, freshness and confidence from model text | Very high | P0 | Chat/repository context is documented; an evidence panel is unverified |
| 3 | Runtime workflow trace | Shows request or command execution across middleware and services | High | P1 | Functions is documented; runtime trace capture is unverified |
| 4 | Guided project tour | Introduces entry points and conventions to new developers | High | P1 | Repository chat and Functions overlap; guided tour is unverified |
| 5 | AI diff review | Flags convention breaks and missing tests before PR review | High | P1 | PR Reviewer is documented; diff-review behavior is unverified |
| 6 | Persistent task workspace | Keeps findings, decisions and open questions across sessions | High | P1 | Plans/Tasks and Memory are documented; persistent workspace UX is unverified |
| 7 | Test impact explorer | Recommends tests and identifies coverage gaps | High | P1 | Test Writer specialist is documented; impact explorer is unverified |
| 8 | Issue/PR-to-code mapping | Links acceptance criteria to implementation areas | High | P1 | PR Reviewer and chat context are documented; mapping UX is unverified |
| 9 | Cross-repository search | Finds patterns and APIs across the organisation | Medium | P2 | Organisation-wide index and Files are documented; proposed UX is unverified |
| 10 | Architecture drift alerts | Detects unwanted coupling introduced by a branch | Medium | P2 | Code Graph is documented; drift alerts are unverified |
| 11 | Codebase health dashboard | Highlights stale, risky or poorly tested modules | Medium | P2 | Graph and Session Usage overlap; health dashboard is unverified |
| 12 | Team glossary and conventions | Records approved domain terms and patterns with owners | Medium | P2 | Agent memory/skills are documented; team glossary is unverified |

## Three feature proposals

### Proposal A — Task-to-impact plan

**Problem:** Developers and coding agents begin implementation with incomplete scope.

**Target users:** New developers, maintainers estimating change scope, and agent operators.

**Solution:** Add a Plan from Task action that retrieves symbols/references, working-tree diffs and tests, clusters affected areas, proposes ordered steps, and attaches evidence.

**Workflow:** Enter task → review scope and assumptions → add/remove paths → generate plan → open evidence → edit/reorder → approve → hand off or save.

**Benefits:** Fewer missed call sites/tests, faster orientation, safer agent prompts and a shared handoff artifact.

**Technical considerations:** Symbol/reference APIs, graph retrieval, working-tree diff data, evidence ranking, constrained planning, editable plan storage and an approval gate.

### Proposal B — Cited evidence panel

**Problem:** Answers can combine committed index state, working-tree state and inference without clear provenance.

**Target users:** Reviewers, newcomers validating unfamiliar claims and maintainers auditing generated guidance.

**Solution:** Split answers into claims and evidence, with source chips, branch/commit labels, working-tree badges, confidence and verify/dispute actions.

**Workflow:** Ask → scan summary → expand evidence → open source/test → mark verified/disputed → refine/share.

**Benefits:** Higher trust, faster verification and clearer indexing gaps.

**Technical considerations:** Answer attribution, snapshot metadata, citation deduplications, branch resolution, privacy-safe telemetry and collapsed evidence UI.

### Proposal C — Runtime workflow trace

**Problem:** Static relationships do not show the actual execution path for middleware, routes, callbacks and external calls.

**Target users:** Backend developers debugging requests, bug fixers and framework learners.

**Solution:** Opt-in local capture for a test or run configuration, correlate runtime events to source and graph symbols, and show a timeline.

**Workflow:** Choose scenario/test → run locally → inspect timeline → filter frames → open source → ask why a branch occurred → generate fix/test plan.

**Benefits:** Faster debugging and clearer executable evidence.

**Technical considerations:** Language adapters, debug integration, source maps, PII/redaction, frame-to-symbol mapping and local opt-in capture.

## Usage reflection

No firsthand usage examples are available in this session. The attached usage-reflection PDF describes report-based examples, not independently performed observations:

| Task | Reported expected help | Reported check | Reflective conclusion |
|---|---|---|---|
| Find Express app creation | Trace public export to `createApplication` | Report says `index.js`, `lib/express.js` and `lib/application.js` were read | Answers need file links per step |
| Identify development workflow | Find scripts and CI setup | Report says package scripts/CI were read and tests ran | Running tests is stronger evidence than a summary |
| Trace a request to routing | Connect `app.handle` to router | Report says static files/tests were reviewed | Static flow is weaker than runtime evidence |
| Plan an unfamiliar change | List affected files, tests and risks | Report says source/tests were compared | Plans need assumptions, gaps and stale-context signals |

These entries are not credited as verified actions for this assistant.

## Unverified or blocked

- Live Code0 UI behavior and screenshots.
- `createApplication`, `app.handle`, `lib/application.js`, source line citations and Express test/build commands.
- Real npm test/lint execution.
- Cited evidence and runtime trace accuracy in the live product.
- Private/incognito browser mode.
