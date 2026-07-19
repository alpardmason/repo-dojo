# State and Safety

Use this reference for initialization, every write, resumption, baseline checks, refresh, and contribution preparation.

## Contents

- [Workspace boundary](#workspace-boundary)
- [State hierarchy](#state-hierarchy)
- [Status semantics](#status-semantics)
- [Source baseline](#source-baseline)
- [Baseline drift](#baseline-drift)
- [Write and interruption protocol](#write-and-interruption-protocol)
- [Source and execution safety](#source-and-execution-safety)
- [Git and external actions](#git-and-external-actions)
- [Operation stop conditions](#operation-stop-conditions)

## Workspace boundary

Resolve one project root: the repository root for an ordinary project or the explicitly selected subproject root for a monorepo track. Require one new learning root directly beneath it. Propose `<project-root>/.repo-dojo/` by default; allow another unused direct-child name when the user selects it during initialization.

Create the root only after the user confirms the proposal. Require the path to be absent or already be a matching Repo Dojo root; never repurpose an unrelated directory. Resolve the project root and every existing destination ancestor before writing. Refuse a learning-root symlink or any destination that escapes the confirmed root after symlink resolution.

Use one project per track. Record one project boundary, local source path, source baseline, target depth, and stage graph. For a monorepo, require one explicit subproject boundary when several materially different choices exist.

Cross-project outputs may read explicitly named tracks, but must not merge their baselines, glossaries, completion states, or operational status.

Treat the learning tree as the only Repo Dojo write scope and every other project path as read-only. Keep generated artifacts, learner templates, state, logs, caches, and temporary outputs inside it. Do not edit project `AGENTS.md`, `.gitignore`, manifests, source files, or other metadata. Use links to source paths and symbols rather than copying source files.

Disclose that the in-project learning root may appear as untracked or modified content in the enclosing checkout. Do not search parent directories for a writable root. An explicitly selected legacy external track may be inspected for status, but do not relocate it or write to it without a separate authorized migration workflow.

## State hierarchy

Use files, not chat history, as the source of truth. Read the nearest applicable state before generating or resuming.

### Learning-root `AGENTS.md`

Preserve only workspace-wide rules:

- purpose and boundary of the learning root;
- absolute learning-root path and source-read-only-outside-root rule;
- learner-owned file protection;
- evidence-label definitions;
- manual one-operation and stage-generation policy;
- project index with source paths;
- the user's Git policy for the learning root; and
- stable navigation conventions.

Keep project-specific progress out of this file.

### Project `AGENTS.md`

Preserve:

```text
Project boundary: <repository or monorepo subproject>
Source path: <absolute local path>
Learning root: <absolute direct-child path>
Recorded baseline: <commit or immutable revision>
Recorded branch or revision label: <value or detached>
Working-tree note: <clean, relevant changes, or unknown>
Goal: <confirmed value or provisional>
Interests: <confirmed values or provisional>
Target depth: <L0-L4 or provisional>
Selected path or mechanism: <value or provisional>
Current focus: <stage>
Environment constraints: <summary>
Deferred evidence: <summary>
Recommended next action: <one manual action>
```

Add a compact stage-status summary and explicit non-goals. Summarize stage state here; keep details in the stage-local file.

### Stage-local `AGENTS.md`

Create one in every generated stage directory and none for ungenerated stages. Preserve:

```text
Stage objective: <question>
Direct prerequisites: <links>
Source baseline: <revision>
Selected artifacts: <files>
Stage status: planned | generated | learner-in-progress | learner-completed | stale
Golden path or mechanism: <value>
Evidence status: <labels and deferred gates>
Learner completion statement: <quoted/summarized statement or not stated>
Protected learner files: <paths>
Known gaps and open questions: <items>
Next action: <one manual action>
```

Do not create one `AGENTS.md` per artifact. Do not duplicate full stage detail in the project file.

### Human-facing navigation

Use the learning-root `README.md` as the project index. Use each project `README.md` as its learning map: depth, baseline, stages, artifact dependencies, status, open questions, next action, and staleness warnings.

Keep operational truth in `AGENTS.md`; keep learner navigation in `README.md`.

## Status semantics

Use only:

- `planned`: proposed but not generated;
- `generated`: content exists and passed bounded validation;
- `learner-in-progress`: learner states work has begun or learner-owned evidence shows it;
- `learner-completed`: learner states completion or supplies qualifying evidence; and
- `stale`: a baseline change or discovered discrepancy materially affects content.

Never infer learner status from file creation, tool execution, a polished AI draft, elapsed time, or a stage number. Current focus is not proof that prior gates passed.

Record verified agent-assisted lab output as tool evidence. Do not relabel it as learner observation. Do not mark learner completion automatically.

Use ownership rules:

- Generated files may be regenerated only within the confirmed operation and current baseline.
- Learner-owned files may receive a new template section only when it cannot overwrite existing content; otherwise ask.
- Collaborative files must retain provenance and uncertainty.

## Source baseline

During orientation, record:

- absolute source path;
- absolute direct-child learning-root path;
- explicit project boundary;
- branch or revision label;
- full commit or other immutable revision;
- relevant working-tree state outside the learning root;
- declared but absent submodules or generated source;
- source-documentation discrepancies that affect anchors; and
- timestamp only when it helps interpret volatile external evidence.

Read repository instructions before source inspection. Validate important documented paths and symbols against the recorded checkout. Prefer path plus symbol anchors; use line numbers only as navigation conveniences.

Match a track by recorded source path and boundary. Do not assume a similarly named directory is the intended track.

Before every source-grounded write, compare current checkout state with the recorded baseline. Exclude the confirmed learning-root path from working-tree comparisons so Repo Dojo does not classify its own files as source drift. For status-only requests, report source drift without writing.

## Baseline drift

When the commit or source content outside the learning root differs, stop the requested generation and present a read-only proposal.

Identify affected referenced paths or symbols when feasible. Distinguish:

- known affected artifacts;
- apparently unaffected artifacts based on bounded evidence; and
- unresolved impact that would require deeper inspection.

Do not mark every artifact stale solely because the commit changed.

Offer exactly these choices:

### Freeze

Retain the old baseline. Record that the current checkout differs. Use read-only Git-object inspection of the old revision when available. Require an existing checkout at the frozen revision or separately authorized worktree action before a runnable lab. Never run current files and label them evidence for the frozen baseline.

### Refresh

Adopt the new baseline. Update only affected generated artifacts and state. Preserve learner-owned evidence and prior observations. Mark unresolved artifacts `stale`; do not silently rewrite them.

Create a refresh report only when useful, listing old and new baselines, changed anchors, current/needs-review/stale classifications, preserved learner evidence, and open validation.

### Fork

Create a separately named track for the same project at the new baseline. Preserve the old track. Copy reusable generated structure only when appropriate, but do not copy learner-completion claims or verified observations as facts about the new revision.

Apply only one confirmed baseline choice per invocation and stop before later-stage generation.

## Write and interruption protocol

For each write:

1. Resolve the project root, direct-child learning root, project, stage, baseline, exact write set, and protected learner paths.
2. Resolve existing ancestors, refuse symlink escapes, and prove that every destination is contained by the learning root.
3. Read every existing destination before editing.
4. Create only directories required for this operation.
5. Generate substantive artifact content before changing state.
6. Validate current source anchors, direct prerequisite links, evidence labels, ownership, execution mode, and relative links.
7. Update stage-local `AGENTS.md` only after its artifacts validate.
8. Update project `AGENTS.md` and `README.md` after stage state.
9. Update learning-root navigation only when its project index changed.
10. Report created and updated files, validation limits, and the next explicit action.
11. Stop after one primary write operation.

If interrupted or failed:

- leave the last valid state summary unchanged where possible;
- never delete or overwrite pre-existing learner content;
- report known new or partial files;
- label incomplete generated files clearly when safe;
- do not mark the operation or stage `generated`; and
- recommend one bounded recovery action.

On resume, trust valid persisted state first, then inspect unindexed files. Do not assume partial files are complete or delete them automatically.

## Source and execution safety

Orientation and generation authorize read-only inspection, not execution or environment mutation.

Treat these as separately authorized actions:

- dependency installation or environment changes;
- execution of build or package manifests;
- model, dataset, wheel, image, or large asset downloads;
- build, benchmark, profiler, or test execution;
- submodule initialization or fetch;
- container launch;
- remote or paid runtime use;
- source instrumentation or edits; and
- learner lab execution.

Treat build manifests, package hooks, repository scripts, and configuration that executes code as executable source. Read them as text during orientation; do not run them to obtain metadata.

Record uninitialized submodules or missing generated sources as source-coverage limits. Never imply absent source was inspected.

Inspect command help and setup state before costly actions. Keep credentials and secrets outside generated examples and learner artifacts. Require explicit cost and access decisions for external environments.

For an authorized lab, configure generated outputs, logs, caches, and temporary directories beneath the learning root. If a tool necessarily writes elsewhere, identify the exact additional paths and obtain separate authority before running it. Lab execution authority alone does not waive workspace confinement.

## Git and external actions

Let the user decide whether the learning root is ignored, tracked by the enclosing checkout, or separately versioned. Never edit ignore files, initialize Git, create or switch branches, create worktrees, commit, push, create remotes, or rewrite history implicitly.

Learning approval does not authorize source-repository Git mutations.

Contribution preparation may write only a learning-local dossier. Require separate workflows and explicit authority before:

- modifying source;
- creating a branch, commit, or fork;
- pushing;
- contacting maintainers;
- opening or editing an issue, discussion, or pull request; or
- publishing an article or presentation.

## Operation stop conditions

- **Ambiguous trigger:** ask the exact routing question and stop.
- **Remote URL only:** request an existing local path and stop.
- **Several projects or boundaries:** request one selection and stop.
- **Legacy external track before a write:** report the location and require a separately authorized migration or a new in-project track.
- **Initialization proposal:** show the proposed roadmap and write set, then stop for confirmation.
- **Confirmed initialization:** write only Stage 0 and root/project state, then stop.
- **Stage or artifact generation:** generate one selected scope, update state last, then stop.
- **Status:** report without writes and stop.
- **Source drift:** show freeze/refresh/fork proposal without writes and stop.
- **Confirmed baseline choice:** apply one choice and stop before generation.
- **Output:** create one output or scaffold and stop before publication.
- **Contribution dossier:** create one dossier and hand off before source or external action.
- **Lab execution:** use a separately authorized execution workflow and do not mark learner completion.
