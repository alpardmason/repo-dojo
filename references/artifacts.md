# Artifact Selection and Composition

Use this reference to select and generate detached learning artifacts without imposing a rigid template.

## Contents

- [Artifact model](#artifact-model)
- [Common contract](#common-contract)
- [Stage profiles](#stage-profiles)
- [Artifact heuristics](#artifact-heuristics)
- [Cross-stage artifacts](#cross-stage-artifacts)
- [Ownership](#ownership)
- [Progressive structure](#progressive-structure)
- [Quality gates](#quality-gates)

## Artifact model

Select only artifacts with distinct learning purposes:

- **Tutorial:** explain and interpret.
- **Lab:** guide prediction, action, observation, explanation, and recording.
- **Checkpoint:** support learner-controlled retrieval and application.
- **Output:** externalize evidence as a note, article, comparison, presentation, or contribution-oriented draft.
- **Extension:** contain an optional branch with a bounded cost and stop condition.

Do not require every type at every stage. Require each generated stage to have:

- an entry contract and direct prerequisites;
- at least one primary learning activity;
- observable completion evidence; and
- a next action or stop condition.

Keep artifacts operationally standalone and pedagogically progressive. Make each artifact usable without chat history, but recall prerequisites briefly instead of repeating earlier tutorials.

## Common contract

Include the relevant subset near the start of every generated artifact:

```text
Project: <name>
Stage: <number and name>
Artifact type: <type>
Purpose: <bounded question>
Target depth: L0-L4 | provisional
Source baseline: <revision>
Direct prerequisites: <links>
Learner-owned inputs: <links or none>
Evidence status: verified | source-derived | historical | inference | mixed | open question
Execution mode: local-runnable | static | remote-designed | hybrid  # labs only
Completion evidence: <observable result>
Deferred evidence: <missing evidence, when applicable>
Next artifact or action: <link, condition, or stop>
```

Omit irrelevant fields instead of rendering empty headings. Preserve baseline, prerequisites, ownership, evidence, and execution mode whenever they affect interpretation.

Compose with three degrees of freedom:

- **Must:** provenance, ownership, status, direct prerequisites, evidence, navigation, and authority boundaries.
- **Should:** a preferred workflow suited to the artifact type.
- **May:** project-specific explanations, diagrams, equations, examples, experiments, and comparisons selected for the learning question.

## Stage profiles

Use this default profile, then adapt it to depth, project type, capability, evidence, and explicit user overrides.

Legend: **R** normally required; **O** optional when useful; **E** may be embodied by an output rubric; **—** normally omitted.

| Stage | Tutorial | Lab | Separate checkpoint | Output | Typical output |
|---|---:|---:|---:|---:|---|
| 0 — Orient | R | O | — | — | Project introduction and learning map |
| 1 — Use and play | R | R | O | O | First-use or troubleshooting note |
| 2 — Purpose and ecosystem | R | O | E | R | Positioning or alternatives note |
| 3 — Mental models | R | O | R | O | Concept or derivation note |
| 4 — Architecture | R | R | E | R | Architecture and invariant note |
| 5 — Trace | O | R | E | R | Trace narrative or dossier |
| 6 — Implementation | R | R | O | R | Mechanism deep dive or experiment report |
| 7 — Synthesis | O | O | E | R | Article, comparison, teach-back, issue, or contribution package |

Treat the output column as learner-owned or substantially collaborative synthesis. Never generate it in isolation and mark learner completion.

When the user requests named artifacts, honor that selection. Do not add defaults merely for structural consistency. Explain only omissions with material prerequisite or evidence consequences.

## Artifact heuristics

### Tutorial

Start from one learning question. Select only sections that help answer it.

Must:

- state objectives and direct prerequisites;
- teach project-independent principles before project vocabulary;
- map the mental model to current project contracts and abstractions;
- explain important behavior, invariants, tradeoffs, and failure modes;
- distinguish nearby concepts likely to be confused;
- anchor source claims to current documentation, code, tests, or authoritative history;
- synthesize the result and prepare the next activity.

Select when useful: historical motivation, derivation, mental-model graph, state machine, ownership map, cost model, worked example, failure interpretation, alternatives, source anchors, production implications, or bounded extensions.

Do not produce command transcripts, exhaustive API references, line-by-line source paraphrases, literature surveys, or generic best-practice sections.

### Lab

Keep one bounded outcome. Include:

1. scope and completion evidence;
2. source baseline, environment, safety, cost, credentials, downloads, and cleanup assumptions;
3. setup verification before installation suggestions;
4. small meaningful tasks;
5. prediction before consequential actions;
6. commands, API calls, tests, searches, debugger steps, or static inspection steps;
7. expected observations labeled as expected;
8. prompts for the learner to record actual evidence;
9. troubleshooting by symptom, likely cause, and next check;
10. verification and cleanup; and
11. no more than a few controlled variations that isolate meaningful controls.

Use when valuable:

```text
Goal -> Predict -> Act -> Observe -> Explain -> Record
```

Do not put prediction prompts before trivial setup. Do not execute the lab merely because it was generated. For unsupported runtime, follow `static-study.md` and declare the execution mode and deferred evidence.

### Checkpoint

Sample a small set of:

- recall of essential contracts;
- explanation in original words;
- prediction under changed input or constraint;
- diagnosis of a plausible failure or performance symptom;
- navigation to relevant documentation, test, type, component, or source symbol;
- application beyond the worked example; and
- reflection on remaining uncertainty.

Provide a self-check rubric describing insufficient, ready, and strong evidence without assigning a score or grade. Keep full solutions separate. Generate solution guidance only after the learner records an attempt and explicitly asks.

### Note

Treat a note as durable personal synthesis, not a compressed tutorial.

- Start from the learner's question, claim, or changed understanding.
- Preserve uncertainty, corrections, and open questions.
- Link evidence and prerequisite artifacts.
- Prefer original explanation over polished completeness.
- Scaffold or edit from learner evidence; never invent personal observations.

### Blog or article

Require an audience, prerequisites, and one defensible thesis or teaching result. Build a narrative rather than concatenating stage notes. Cite public claims, disclose limitations, remove irrelevant private progress detail, and make the result understandable outside the learning workspace.

Label AI assistance. Do not treat a polished draft as learning evidence. Require separate explicit authorization before publication.

### Comparison

Use comparable questions, workloads, boundaries, evidence bars, and terminology. Distinguish shared abstractions from superficially similar names. Read only explicitly named tracks, preserve their independent state, and write to one chosen destination.

### Contribution dossier

Include problem statement, evidence, reproduction or proposal, project scope, alternatives, likely change boundary, verification plan, contribution requirements, open questions, and risks. Prepare external work without performing it.

### Extension

State why the branch matters, who benefits, prerequisites, extra cost or capability, one bounded exercise, a stop condition, and how it reconnects to the main path. Omit an extension file when a short list of next questions is sufficient.

## Cross-stage artifacts

Create these lazily:

- **Learning map:** required at initialization; show depth, baseline, dependency graph, status, open questions, next action, and staleness.
- **Glossary:** create when terminology begins recurring; define project-independent meaning first, current source anchor, first stage, and confusable terms.
- **Learner notebook:** create before the first learner-run lab or self-test; protect all learner entries.
- **Question backlog:** create when questions need durable tracking; learner owns priorities.
- **Source-reading index:** create from architecture depth onward; organize by learning question and explain why each source matters.
- **Architecture and invariant atlas:** create for L2 or deeper when shared diagrams, ownership, topology, and invariants would otherwise duplicate.
- **Trace dossier:** create for L2 or deeper to preserve the selected lifecycle and its state ledger.
- **Experiment card:** create when a correctness or performance claim needs verification.
- **Synthesis or contribution dossier:** create only when the selected depth or user request needs it.
- **Refresh report:** create only after baseline drift and a confirmed refresh operation.

Do not create empty directories or placeholder artifacts before they are needed.

## Ownership

| Ownership | Examples | Rule |
|---|---|---|
| Generated | Tutorials, labs, checkpoints, navigation, glossary entries, trace guidance | Generate when selected; never equate with learner completion |
| Learner-owned | Predictions, outputs, actual observations, answers, explanations, personal notes, question priorities | Create templates only; never overwrite, invent, or silently polish |
| Collaborative | Evidence classifications, corrected diagrams, experiment cards, deep dives, articles, comparisons, dossiers | Record learner, tool, source, and AI provenance |

Before editing an existing artifact, read its ownership and current contents. Ask or choose a new filename rather than silently overwriting learner-owned text.

## Progressive structure

Use a structure like this, creating only needed paths:

```text
<project-root>/.repo-dojo/      # confirmed learning root
├── AGENTS.md
├── README.md
└── <project>/
    ├── AGENTS.md
    ├── README.md
    ├── stages/
    │   ├── 00-orient/
    │   │   ├── AGENTS.md
    │   │   └── introduction.md
    │   └── <generated-stage>/
    │       ├── AGENTS.md
    │       └── <selected-artifacts>.md
    ├── references/      # create lazily
    ├── experiments/     # create lazily
    ├── outputs/         # create lazily
    └── learner/         # create before learner evidence is needed
```

List only direct prerequisites in each artifact. Keep the complete dependency graph in the learning map. Give each concept one canonical explanation and use short recall bridges elsewhere.

## Quality gates

Before accepting any artifact, verify:

1. Every section serves the bounded learning question.
2. Project claims resolve to current authoritative evidence at the recorded baseline.
3. Observed, expected, source-derived, historical, inferred, and open claims remain distinct.
4. Prerequisites are linked without duplication.
5. Structure is proportional; no empty headings, fixed word counts, decorative diagrams, or boilerplate.
6. Learner-owned evidence is protected and never invented.
7. Labs state execution mode, authority, troubleshooting, verification, cleanup, deferred evidence, and how all generated outputs, logs, caches, and temporary files remain inside the learning root; otherwise they name the exact separately authorized paths.
8. Checkpoints test understanding beyond verbatim repetition and keep solutions separate.
9. Outputs declare audience, ownership, evidence, uncertainty, and publication state.
10. Relative links resolve and the next action is explicit.
11. No artifact is marked complete merely because generated sections exist.
