# Repo Dojo

Repo Dojo is a Codex skill for learning production-oriented open-source projects through staged, persistent, source-grounded manuals. It coordinates the learning process while keeping the learner in control of stage generation, evidence, execution, and contribution work.

## Learning model

Repo Dojo separates learning order from learning depth:

| Stage | Focus |
|---|---|
| 0 — Orient | Bound the project, environment, questions, and target depth |
| 1 — Use and play | Learn observable behavior through one narrow path |
| 2 — Purpose and ecosystem | Understand why the project exists and when to use it |
| 3 — Core mental models | Build the minimum theory, state, invariants, and cost models |
| 4 — Architecture | Map components, boundaries, ownership, and engineering choices |
| 5 — End-to-end trace | Follow one real command or operation through the system |
| 6 — Focused implementation | Read one to three important mechanisms deeply |
| 7 — Synthesize and contribute | Produce notes, articles, comparisons, or contribution dossiers |

Target depths range from L0 Scout through L3 Contributor-ready, with L4 treated as a long-term specialist trajectory rather than a curriculum completion badge.

## What the skill does

- Initializes one persistent learning track for one existing local checkout.
- Creates its dedicated learning root inside the project, defaulting to `<project-root>/.repo-dojo/`.
- Confines Repo Dojo-managed files, logs, caches, and temporary outputs to that directory.
- Proposes a roadmap before writing any learning files.
- Generates only explicitly requested stages or artifacts.
- Produces detached tutorials, labs, checkpoints, notes, articles, and contribution-oriented outputs when useful.
- Persists progress in learning-local `AGENTS.md` files so a later Codex task can resume from disk.
- Detects source-baseline drift and offers freeze, refresh, or fork.
- Uses static study with explicit evidence ceilings when the maintained runtime is unavailable.
- Protects learner-authored observations, answers, notes, and completion claims.

Repo Dojo does not clone repositories, modify studied source, install dependencies, execute labs, publish content, submit contributions, or perform Git operations without separate authorization.

## Usage

Invoke the skill explicitly:

```text
Use $repo-dojo to initialize a staged learning track for the project in the current directory.
```

Common follow-up requests include:

```text
Generate Stage 1 using the recommended artifacts.
Generate only the Stage 3 tutorial and checkpoint.
Resume my learning track.
Refresh this track after the source repository changed.
Turn my Stage 5 evidence into a technical note.
Prepare a contribution dossier from my recorded evidence.
```

An ambiguous request such as “Help me learn this repository” receives one routing question asking whether the user wants a one-off explanation or a persistent staged workspace.

## Repository layout

```text
repo-dojo/
├── SKILL.md                    # Runtime routing and orchestration
├── agents/
│   └── openai.yaml             # Codex UI metadata
├── references/
│   ├── process.md              # Stages, depth, evidence, progression
│   ├── artifacts.md            # Artifact selection and composition
│   ├── state-and-safety.md     # Persistence, baselines, authorization
│   └── static-study.md         # Capability-gated learning
├── design/                     # Development-only design evidence
├── AGENTS.md                   # Repository development guidance
├── README.md
└── LICENSE
```

Only `SKILL.md`, `agents/`, and `references/` belong in the installed runtime copy. The design documents are retained for development and are never loaded during normal skill execution.

## Installation

Install the runtime files under `$CODEX_HOME/skills/repo-dojo`, defaulting to `~/.codex/skills/repo-dojo`:

```text
~/.codex/skills/repo-dojo/
├── SKILL.md
├── agents/openai.yaml
└── references/
```

After installation, Repo Dojo becomes available to new Codex turns as `$repo-dojo`.

## Validation

Run the official skill validator from the repository root:

```bash
UV_CACHE_DIR=/private/tmp/uv-cache uv run --with pyyaml python \
  /Users/mason/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
```

Version one has also been forward-tested for ambiguous routing, proposal-before-write initialization, bounded Stage 0 generation, fresh-context resumption, unsupported-runtime static study, and source-baseline drift.

## License

Repo Dojo is available under the [MIT License](LICENSE).
