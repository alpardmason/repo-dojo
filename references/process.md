# Learning Process

Use this reference to select stages, depth, entry and exit evidence, and advancement behavior.

## Contents

- [Two-axis model](#two-axis-model)
- [Stages 0 through 7](#stages-0-through-7)
- [Depth levels](#depth-levels)
- [Selecting a target depth](#selecting-a-target-depth)
- [Progression and evidence](#progression-and-evidence)
- [Parallel learning lanes](#parallel-learning-lanes)
- [Session loop](#session-loop)

## Two-axis model

Keep **stage** and **depth** separate:

- A stage defines the order of exploration.
- A depth level defines the outcome worth pursuing for this project.

Do not generate every stage merely because the sequence contains eight stages. Stop at the selected depth or loop through Stages 5 through 7 for another mechanism when explicitly requested.

## Stages 0 through 7

### Stage 0 — Orient

**Question:** What is this project, what does it own, and how deeply should it be studied?

Inspect the source baseline, repository rules, boundaries, public interfaces, maintained environment, contribution expectations, local capabilities, one narrow candidate workload, user questions, and non-goals.

**Primary evidence:** project card, capability boundary, provisional roadmap, and explicit non-goals.

**Exit reflection:** Explain the project without marketing language, name its primary boundary, and justify or defer the target depth.

### Stage 1 — Use and play

**Question:** What observable behavior does the project provide?

Use one smallest maintained command, API call, or test when separately authorized for execution. Change one meaningful control and inspect one safe failure. Record inputs, outputs, configuration, environment, timing or resources when relevant, and discrepancies from documentation.

When the maintained path cannot run, use a static interface activity and carry the runnable gate as deferred.

**Primary evidence:** reproducible playbook and experiment log, or a static public-contract map with an explicit evidence ceiling.

**Exit reflection:** Reproduce and explain the golden path, predict one changed control, and diagnose one failure. Static work may complete the bounded activity but not the runnable-use gate.

### Stage 2 — Purpose and ecosystem

**Question:** Why does the project exist, and when should or should it not be chosen?

Investigate the original problem, users, scope, non-goals, compatibility promises, meaningful alternatives, tradeoffs, adoption evidence, maintainership, and relevant history. Treat popularity as a question, not a premise.

**Primary evidence:** problem-and-ecosystem map or learner-owned positioning note.

**Exit reflection:** Defend when to use and avoid the project, with current evidence rather than reputation.

### Stage 3 — Core mental models

**Question:** What minimum concepts make project behavior predictable?

Teach vocabulary in project-independent language first. Establish semantic contracts, state, invariants, failure model, a baseline mechanism, and a bounded cost model. Connect each idea to Stage 1 evidence and later source questions. Defer derivations that the selected depth does not need.

**Primary evidence:** core-concepts tutorial and focused mechanism notes or checkpoint.

**Exit reflection:** Predict behavior under a changed workload and state which assumptions could invalidate the prediction.

### Stage 4 — Architecture

**Question:** How is the project divided, and why?

Map entrypoints, configuration, domain objects, orchestration, execution, cache or persistence, outputs, tests, benchmarks, and observability. Track processes, threads, devices, state owners, lifetimes, mutation, cleanup, public contracts, extension points, and key engineering choices.

**Primary evidence:** component map, ownership table, invariant ledger, and source-reading index.

**Exit reflection:** Place a new request in the correct components and predict which boundaries a change crosses.

### Stage 5 — End-to-end trace

**Question:** How does the Stage 1 operation actually happen?

Reuse the same golden path. Follow real entrypoints, types, calls, messages, state transitions, validation, allocation, scheduling, execution, output, cancellation, failure, and cleanup. Mark branches that were not executed or verified.

**Primary evidence:** sequence diagram and trace ledger anchored to current paths and symbols.

**Exit reflection:** Narrate the lifecycle, locate controlling source, and name an enforced invariant and failure path.

### Stage 6 — Focused implementation

**Question:** Which one to three mechanisms deserve implementation-level mastery?

For each selected mechanism:

1. State the question and prediction.
2. Read the public contract and focused tests.
3. Study a reference or simple implementation.
4. Derive the relevant algorithm, state machine, or cost model.
5. Read optimized implementation and dispatch conditions.
6. Design or run a focused verification under separate execution authority.
7. Use history or profiling only to answer a stated question.
8. Explain tradeoffs and failure modes in original words.

**Primary evidence:** implementation deep dive and experiment card.

**Exit reflection:** Change an input or constraint, predict the code path, verify when possible, and explain why the implementation differs from the baseline.

### Stage 7 — Synthesize and contribute

**Question:** Can the understanding create value for someone else?

Choose the smallest justified output: private teach-back, article, comparison, reproduction, issue dossier, documentation proposal, test or benchmark proposal, or bounded contribution package. Search current project material and align with maintainer scope before proposing external work.

**Primary evidence:** learner-owned or collaborative synthesis with explicit provenance.

**Exit reflection:** Defend every important claim and show that any contribution proposal matches project requirements. Keep publication and contribution execution separately authorized.

## Depth levels

| Level | Target outcome | Typical coverage | Evidence expectation |
|---|---|---|---|
| L0 — Scout | Decide whether further study is worthwhile | Stages 0–2, shallow Stage 1 | Project card, static or runnable interface review, ecosystem map |
| L1 — User | Use the project safely for one bounded task | Stages 0–3, strong Stage 1 | Reproducible playbook, configuration understanding, failure diagnosis |
| L2 — Architecture reader | Explain the system and trace one path | Stages 0–5 | Architecture and invariant map, source index, end-to-end trace |
| L3 — Contributor-ready | Prepare and defend a bounded contribution | Stages 0–7 with one to three deep dives | Focused tests or experiments and a contribution dossier |
| L4 — Specialist trajectory | Reason across subsystems and releases | Repeated Stage 5–7 loops over time | Sustained reviews, investigations, design work, and contributions |

Treat L4 as a trajectory, never as completion produced by one generated curriculum.

## Selecting a target depth

Let the user specify a level directly, request a recommendation, or keep it provisional.

When recommending, assess without a mechanical score:

- career or practical relevance;
- conceptual leverage across projects;
- sustained personal interest;
- local verifiability;
- architecture accessibility for the learner;
- realistic contribution surface; and
- unique learning value.

Recommend one level with evidence and meaningful alternatives, then require user confirmation before recording it as settled. Do not reduce depth automatically because runtime evidence is locally unavailable; instead preserve capability ceilings.

Use these defaults only as guidance:

- Choose L3 for one or two central, verifiable projects with a bounded contribution surface.
- Choose L2 for important architecture comparisons or broad production systems.
- Choose L1 for tools needed for safe practical use.
- Choose L0 for scouting, prerequisites, or low-current-interest projects.
- Enter L4 only after real contribution experience reveals a specialist direction.

## Progression and evidence

Use these evidence labels consistently:

- **Verified:** observed with a recorded command, test, debugger, profiler, or direct filesystem check.
- **Source-derived:** supported by current code, tests, or repository documentation but not executed for this claim.
- **Historical:** supported by a dated authoritative paper, release note, issue, discussion, or maintainer statement.
- **Inference:** reasoned but not directly stated or fully verified.
- **Open question:** unresolved and consequential.

Do not equate generated artifacts with learner progress. Use:

- `planned` for proposed work;
- `generated` for valid guidance that exists;
- `learner-in-progress` only from learner statement or learner-owned evidence;
- `learner-completed` only from learner statement or evidence; and
- `stale` when baseline change affects an artifact.

Let the user request any next stage. When prerequisite evidence is missing, name the gap, explain the consequence, recommend one bounded remedy, and honor the user's learning choice unless safety or authorization prevents it. Never grade or assign readiness.

Permit an output self-check rubric to replace a separate checkpoint when it tests the same explanation, prediction, diagnosis, navigation, and application goals.

## Parallel learning lanes

Develop these throughout the stages rather than as large prerequisites:

- **Repository and Git literacy:** search, diffs, commits, branches, tags, remotes, and safe recovery; do not perform Git mutations implicitly.
- **Code reading:** begin with contracts, examples, tests, types, names, and data flow; keep a question and hypothesis ledger.
- **Testing and empirical engineering:** establish correctness before performance; control workload, warm-up, synchronization, environment, and variance.
- **Community literacy:** learn governance, contribution rules, issue search, review etiquette, and why rejection or delay can be normal.
- **Communication:** predict before inspecting, explain in original words, draw from memory, and correct prior artifacts visibly.

## Session loop

Keep each session bounded:

```text
Question -> Predict -> Inspect -> Observe -> Explain -> Record
```

End when the question is answered or narrowed, not after an arbitrary number of files.
