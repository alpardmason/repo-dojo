# Repo Dojo Development Guidance

## Project status

Repo Dojo version one is implemented in this development repository. Runtime skill files live at the repository root and under `agents/` and `references/`; development-only design evidence lives under `design/`. Do not load `design/` during normal skill execution, and do not place copies of studied open-source repositories here.

The final design defense passed on 2026-07-17 under explicit implementation approval. A revised in-project learning-root contract passed its transition defense on 2026-07-19 and is implemented. Continue implementation and verification within the accepted contract. Return to design only if implementation exposes a material gap.

## Tech stack and environment

- Runtime package: a Markdown-based Codex skill named `repo-dojo`.
- Package files: `SKILL.md`, `agents/openai.yaml`, and four files under `references/`.
- Version one deliberately has no scripts or assets.
- Development evidence: Markdown documents under `design/`.
- Repository-facing documentation: `README.md` and MIT `LICENSE`; exclude both from the installed runtime copy.
- Installed runtime location: `/Users/mason/.codex/skills/repo-dojo`.
- Studied repositories remain external to this directory; only their confirmed in-project learning roots are writable during Repo Dojo operations.

## Durable decisions

- Use the display name **Repo Dojo** and invocation `$repo-dojo`.
- Activate only for explicit invocation or explicit staged or durable learning intent.
- Ask one short routing question for ambiguous repository-learning intent.
- Use one existing local checkout and one project per learning track.
- Create the learning root directly under the resolved project root, defaulting to `.repo-dojo/`.
- Confine all Repo Dojo-managed writes to that learning root; keep every other project path read-only.
- Persist learning state in the learning tree's local `AGENTS.md` files.
- Generate only explicitly requested stages or artifacts.
- Permit at most one primary write operation per invocation.
- Treat lab execution as separately authorized normal execution, outside the seven core operations.
- Use static study with explicit evidence ceilings when the maintained runtime is unavailable.
- Never fabricate learner evidence, runtime observations, or completion claims.
- Preserve learner-owned notes and evidence during generation and baseline refresh.
- Keep `SKILL.md` focused on stable routing and load the four references conditionally.
- Never load development-only `design/` files during normal skill execution.
- Keep repository documentation in the development repository while installing only runtime files.

### 2026-07-19 in-project learning boundary

- **Decision:** Put each learning root directly under its resolved project root, defaulting to `.repo-dojo/`, and allow Repo Dojo-managed writes only beneath that directory.
- **Context:** The original sibling-folder model kept the source checkout untouched but separated learning material from the project it explains. “No pollution” now means one isolated in-project directory rather than an out-of-project workspace.
- **Alternatives considered:** keep the sibling `<repository-name>-learning/` model; use a shared parent-level `learning/` collection; or scatter stage files beside source directories.
- **Rationale:** A single direct-child directory keeps learning and source co-located, gives deletion and review one clear boundary, preserves the existing root/project/stage hierarchy, and avoids modifying `.gitignore` or other project files.

## Common errors and pitfalls

### Learning files escape the in-project root

- **Symptom:** Repo Dojo creates a sibling learning folder, edits `.gitignore`, or writes generated files, caches, logs, or temporary outputs elsewhere in the studied project.
- **Root cause:** Interpreting “no pollution” as “outside the repository” instead of “one dedicated directory inside the project root.”
- **Fix:** Move or regenerate only the affected Repo Dojo-owned artifacts under the confirmed direct-child learning root; preserve learner-owned content and do not silently delete the old location.
- **Prevention:** Default to `<project-root>/.repo-dojo/`, resolve existing ancestors, reject symlink escapes, validate every write target against the confirmed root, and require separate authorization when a lab cannot remain confined.

### Learning-root files look like source drift

- **Symptom:** Generating or editing learning artifacts triggers a baseline-drift warning even though source content and the recorded commit are unchanged.
- **Root cause:** The in-project learning directory was included in the working-tree comparison.
- **Fix:** Reassess drift while excluding the confirmed learning-root path.
- **Prevention:** Record the learning-root path in local state and exclude it from source working-tree drift checks.

### Studied source appears inside this repository

- **Symptom:** A cloned or copied open-source project is present under `repo-dojo/`.
- **Root cause:** Confusing design pilots or future learning inputs with skill resources.
- **Fix:** Remove the copied project from the proposed change without altering its external checkout.
- **Prevention:** Reference external projects by path and keep paper pilots as Markdown design evidence only.

### Design documents are loaded as runtime guidance

- **Symptom:** Runtime execution reads paper pilots, design diaries, or duplicated policy text under `design/`.
- **Root cause:** Treating development evidence as runtime instructions.
- **Fix:** Distill stable procedures into `SKILL.md` and the four planned references.
- **Prevention:** Follow `design/skill-package-design.md`; keep every runtime reference directly linked from `SKILL.md` and never link to `design/`.

### State claims outrun evidence

- **Symptom:** A stage is marked completed after generated content or tool execution alone.
- **Root cause:** Conflating artifact generation, verified tool output, and learner completion.
- **Fix:** Restore the last valid state and record the evidence category accurately.
- **Prevention:** Apply the write ordering and interruption rules in `references/state-and-safety.md`.

### Source drift is ignored

- **Symptom:** New source-grounded artifacts are generated against a checkout that differs from the recorded baseline.
- **Root cause:** Skipping the baseline gate.
- **Fix:** Stop and offer freeze, refresh, or fork before generation.
- **Prevention:** Load state-and-safety rules for every generation, resume, refresh, or contribution operation.

### Official validator cannot import PyYAML

- **Symptom:** `quick_validate.py` exits with `ModuleNotFoundError: No module named 'yaml'`.
- **Root cause:** The host Python running the skill-creator validator lacks PyYAML.
- **Fix:** Run the official script in an isolated uv environment with `UV_CACHE_DIR=/private/tmp/uv-cache uv run --with pyyaml python .../quick_validate.py .`.
- **Prevention:** Do not add PyYAML to Repo Dojo; it is a validator dependency, not a runtime dependency.

### Local installation includes development files

- **Symptom:** The installed Codex skill contains `design/`, `AGENTS.md`, `README.md`, or `LICENSE`.
- **Root cause:** Copying the entire development repository instead of the runtime package.
- **Fix:** Install only `SKILL.md`, `agents/openai.yaml`, and the four files under `references/`.
- **Prevention:** Compare the installed file list and byte contents with the runtime sources before validating.

## Design artifacts

- `design/roadmap.md`: initial inference-runtime learning roadmap and project examples.
- `design/learning-process.md`: stages, depth levels, advancement, and project-learning lifecycle.
- `design/learning-artifacts.md`: detached artifact types, ownership, and persistence layout.
- `design/template-design.md`: heuristic artifact composition instead of fixed templates.
- `design/skill-interaction.md`: user interaction and manual stage lifecycle.
- `design/skill-scope.md`: trigger, source, project-boundary, and non-goal contract.
- `design/skill-package-design.md`: planned installed-skill package and progressive disclosure.
- `design/skill-routing-design.md`: deterministic operation router and write protocol.
- `design/skill-defense-criteria.md`: implementation-transition defense and acceptance scenarios.
- `design/design-smoke-test-mlx-lm.md`: locally plausible application-project paper pilot.
- `design/design-smoke-test-flash-attention.md`: hardware-gated static-study paper pilot.

## Final defense status

The final design defense reported PASS on 2026-07-17. The in-project learning-root revision reported PASS on 2026-07-19 after adding direct-child placement, write confinement, Git visibility, drift exclusion, and validation scenarios. Evidence covered coherent triggers, deterministic routing, durable resumption, evidence-safe pedagogy, source-baseline handling, authorization boundaries, progressive disclosure, an implementable package plan, and isolated forward testing.

Do not rerun the defense for routine version-one implementation work. If a material gap requires revising the contract, persist the design change and require renewed implementation approval before transitioning back.

## Verified commands and checks

Run structural validation after runtime changes:

```text
UV_CACHE_DIR=/private/tmp/uv-cache uv run --with pyyaml python /Users/mason/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
```

Verified on 2026-07-17:

- official skill validation: pass;
- `SKILL.md`: 218 lines, below the 500-line target;
- runtime files contain no TODO placeholders or repository-specific hardcoded source paths;
- all direct runtime-reference links resolve;
- Markdown fences are balanced;
- ambiguous request: exactly one routing question and no writes;
- local initialization: proposal before write, then exactly six Stage 0 files after confirmation;
- fresh-context resume: status reconstructed without writes;
- unsupported CUDA fixture: static-first proposal with correctness and performance gates deferred;
- source drift: freeze, refresh, and fork proposal with byte-identical learning files; and
- all disposable forward-test fixtures removed after validation.
- repository `README.md` links and Markdown fences: pass;
- MIT license added with `Repo Dojo contributors` as the copyright holder;
- clean runtime copy installed at `/Users/mason/.codex/skills/repo-dojo`;
- installed copy contains exactly six runtime files and excludes development documentation; and
- official validator run against the installed location: pass.

Verified on 2026-07-19:

- development and installed skill validation: pass;
- `SKILL.md`: 222 lines;
- new initialization proposal targets `<project-root>/.repo-dojo/` and performs no proposal-phase writes;
- runtime files contain no remaining parent-level or sibling learning-root rule;
- all Markdown links resolve and fences are balanced;
- installed copy contains exactly the six runtime files and matches their development sources; and
- disposable forward-test fixture removed after validation.

After changing or moving design documents:

1. verify all local Markdown links resolve;
2. verify fenced code blocks are balanced;
3. verify no studied repository exists under this directory; and
4. verify accepted decisions are not still described as open questions.
