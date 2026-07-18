# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Claude Code guidance

- Treat `AGENTS.md` as the canonical shared development guidance. Keep this file limited to Claude Code-specific interpretation rather than duplicating shared rules.
- Repo Dojo is a cross-host Agent Skill with a Codex-first release contract. Preserve Codex behavior while adding Claude Code support; prefer additive compatibility over parallel copies of the skill.
- Keep `SKILL.md` and `references/` host-neutral. `agents/openai.yaml` is Codex interface metadata and must not be treated as a Claude Code subagent definition.
- The documented Codex invocation uses `$repo-dojo`; Codex also accepts `@` and `/`. Claude Code's explicit invocation is `/repo-dojo`. Preserve existing forms when documenting another host.
- Do not add Claude-only skill frontmatter such as `allowed-tools`, `context`, `agent`, or `model` unless a verified requirement justifies the behavioral or permission change.
- The tracked checkout currently has no `design/` directory. Treat the design inventory in `AGENTS.md` as historical unless those files are restored.

## Runtime architecture

`SKILL.md` is the router and stable orchestration contract. It selects one logical Repo Dojo operation, applies source, state, capability, baseline, and authorization gates, then loads only the relevant reference:

- `references/process.md` defines stages, depth, and evidence semantics.
- `references/artifacts.md` defines artifact selection, ownership, and quality gates.
- `references/state-and-safety.md` defines persistent learning state, source baselines, write ordering, and authorization boundaries.
- `references/static-study.md` defines evidence ceilings and fallback study modes for unavailable runtimes.

The runtime package has no scripts, assets, build step, or runtime dependencies. Repository documentation and development guidance are not part of the installed skill.

## Validation

Run the Codex structural validator after changing runtime files:

```bash
CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"
UV_CACHE_DIR=/private/tmp/uv-cache uv run --with pyyaml python \
  "$CODEX_HOME/skills/.system/skill-creator/scripts/quick_validate.py" .
```

There is currently no unit-test suite or single-test command. Runtime changes require focused scenario checks for the affected routing or safety contract, followed by regression checks for ambiguous routing, proposal-before-write initialization, bounded Stage 0 generation, read-only resume, static-study fallback, and baseline drift. Validate Codex and Claude Code discovery and invocation separately when changing cross-host behavior.
