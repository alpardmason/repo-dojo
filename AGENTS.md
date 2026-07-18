# Repo Dojo Development Guidance

## Project status

Repo Dojo version one is implemented in this development repository. Runtime skill files live at the repository root and under `agents/` and `references/`; development-only design evidence lives under `design/`. Do not load `design/` during normal skill execution, and do not place copies of studied open-source repositories here.

The final design defense passed on 2026-07-17 under explicit implementation approval. Continue implementation and verification within the accepted version-one contract. Return to design only if implementation exposes a material gap.

## Tech stack and environment

- Runtime package: a Markdown-based Codex skill named `repo-dojo`.
- Package files: `SKILL.md`, `agents/openai.yaml`, and four files under `references/`.
- Version one deliberately has no scripts or assets.
- Development evidence: Markdown documents under `design/`.
- Repository-facing documentation: `README.md` and MIT `LICENSE`; exclude both from the installed runtime copy.
- Installed runtime location: `/Users/mason/.codex/skills/repo-dojo`.
- Studied repositories remain external to this directory and are read-only inputs.

## Durable decisions

- Use the display name **Repo Dojo** and invocation `$repo-dojo`.
- Activate only for explicit invocation or explicit staged or durable learning intent.
- Ask one short routing question for ambiguous repository-learning intent.
- Use one existing local checkout and one project per learning track.
- Keep learning artifacts outside the studied source repository in a user-selected folder.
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

## Common errors and pitfalls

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

The final design defense reported PASS on 2026-07-17. Evidence covered coherent triggers, deterministic routing, durable resumption, evidence-safe pedagogy, source-baseline handling, authorization boundaries, progressive disclosure, an implementable package plan, and isolated forward testing.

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

After changing or moving design documents:

1. verify all local Markdown links resolve;
2. verify fenced code blocks are balanced;
3. verify no studied repository exists under this directory; and
4. verify accepted decisions are not still described as open questions.
