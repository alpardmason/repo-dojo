# Static Study and Capability-Gated Learning

Use this reference only when the maintained runtime is unavailable, expensive, remote, hardware-gated, or source-incomplete.

## Contents

- [Capability matrix](#capability-matrix)
- [Execution modes](#execution-modes)
- [Select the fallback](#select-the-fallback)
- [Design a static lab](#design-a-static-lab)
- [Evidence ceilings](#evidence-ceilings)
- [Surrogates and alternatives](#surrogates-and-alternatives)
- [Remote-runtime upgrade](#remote-runtime-upgrade)
- [Containers, submodules, and source anchors](#containers-submodules-and-source-anchors)

## Capability matrix

Inspect capabilities before recommending a runnable artifact. Record only relevant rows:

| Capability | Local status | Evidence | Consequence |
|---|---|---|---|
| Source and documentation inspection | available / limited / unavailable | path checks | Static scope |
| Complete backend source | available / incomplete | submodule or generated-source state | Reading ceiling |
| Host OS and architecture | value | system evidence | Compatibility |
| Language runtime and package | available / absent / incompatible | version/help checks | Import or CLI feasibility |
| Compiler or build toolchain | available / absent / incompatible | version checks | Build feasibility |
| Required accelerator and driver | available / absent / unknown | device checks | Kernel execution feasibility |
| Correctness tests | locally feasible / gated | maintained test requirements | Runtime correctness gate |
| Profiling and benchmark path | locally feasible / gated | tool and device requirements | Performance gate |
| External environment | confirmed / possible / unavailable | user statement | Remote-designed option |

Do not install, build, import unsafe build modules, initialize submodules, start containers, or access remote systems merely to fill the matrix.

## Execution modes

Label every lab with exactly one mode:

- **`local-runnable`:** The maintained operation can run in the recorded local environment after any separately approved setup.
- **`static`:** The activity uses documentation, source, tests as text, hand-worked examples, or read-only repository evidence without claiming maintained runtime execution.
- **`remote-designed`:** The procedure targets a specified external environment but has not been executed there.
- **`hybrid`:** Some evidence runs locally while hardware- or environment-specific evidence remains static or remote.

Do not relabel a lab based on a plan. Change its evidence only after actual recorded execution.

## Select the fallback

When the learner's goal is repository understanding and the maintained path cannot run locally:

1. Recommend **static study first**.
2. Explain what static work can establish.
3. Name the exact runtime, correctness, or performance evidence it cannot establish.
4. Offer no more than two viable alternatives.
5. Let the user choose without changing target depth automatically.

Consider alternatives in this order:

- a local conceptual surrogate when hands-on semantics matter; and
- a supported external environment when maintained implementation evidence matters.

Recommend a different locally supported project only when hands-on execution matters more than this specific repository.

Require one material track choice before generation when backend, architecture, API family, or implementation generation changes source anchors, prerequisites, or future labs. Recommend a beginner-suitable common contract first rather than asking the user to choose among low-level files.

## Design a static lab

Make a static lab active and falsifiable rather than a reading list. Adapt this sequence:

1. Verify the recorded source revision and applicable instructions.
2. Verify current public paths and symbols.
3. State the semantic contract in project-independent terms.
4. Map a tiny input, state, shape, or request example by hand.
5. Predict a meaningful variation or failure.
6. Inspect a maintained reference implementation or correctness oracle as text.
7. Compare the reference contract with the public wrapper or entrypoint.
8. Trace to the first unavailable build, extension, device, process, or network boundary.
9. Classify each conclusion by evidence label.
10. Record source-completeness and documentation discrepancies.
11. State the capability needed to replace each deferred claim.

Allow standalone CPU code, simulation, or hand calculation only when it teaches transferable semantics. Label it as evidence for the surrogate or baseline, never for the studied optimized implementation.

Static completion evidence may include:

- public-contract map;
- input/output or shape analysis;
- correctness-oracle map;
- source-derived call-path ledger;
- dispatch-condition table;
- capability matrix;
- evidence-boundary statement; and
- remote verification plan.

## Evidence ceilings

Apply these non-equivalences:

- Hand-worked or CPU baseline evidence establishes semantic understanding, not optimized execution.
- Static tracing establishes a plausible current source path, not that the path executed.
- A remote-designed lab is a plan, not runtime evidence.
- Successful import or launch is not correctness evidence.
- A correctness run is not performance evidence.
- One benchmark result does not establish general performance.
- Container availability does not establish accelerator access.
- Present wrapper source does not establish inspection of missing generated or submodule backend source.

Carry deferred evidence into project and stage state. Permit explicit conceptual, ecosystem, theory, architecture, and static-trace progression while preserving the gap.

Do not claim:

- an L1 safe-user outcome without required maintained runtime evidence;
- runtime correctness without a supported execution and comparison;
- performance competence without controlled benchmark evidence; or
- implementation mastery of source that is absent or inaccessible.

An L2 source-oriented architecture outcome may be reasonable with runtime claims explicitly unverified.

## Surrogates and alternatives

Use a local conceptual surrogate only when it answers the stage's learning question. Record:

- which concept transfers;
- which project behavior does not;
- the surrogate environment and implementation;
- evidence produced; and
- the stop condition before the study drifts into a different project.

Examples of valid transfer include baseline attention semantics, a scheduler simulation, a tiny state machine, or manual cache-size calculation. Do not treat matching terminology as matching architecture.

For an external environment alternative, state required device, OS, driver, compiler, package, storage, network, cost, and access constraints only to the detail supported by current project documentation. Do not choose a provider or incur cost.

## Remote-runtime upgrade

When the user says suitable external hardware is available:

1. Ask only for constraints that change the procedure: access method, device, permissions, maintained software versions, storage, network, cost, and data-transfer rules.
2. Generate a `remote-designed` lab without accessing the environment unless separately authorized.
3. Require the execution record to capture:
   - environment identifier without secrets;
   - device and driver;
   - OS, compiler, runtime, and framework versions;
   - source revision and submodule or generated-source state;
   - build or artifact provenance;
   - input shapes, dtypes, configuration, and tolerances;
   - commands and outputs;
   - failures and deviations; and
   - cleanup.
4. Promote only the claims supported by the recorded run to verified.

For performance work, also require workload controls, baseline, warm-up, synchronization, measurement window, repetitions, variance, profiler overhead, and relevant resource metrics.

## Containers, submodules, and source anchors

Treat a container image or Docker CLI as packaging evidence only. Verify actual device pass-through, driver compatibility, runtime permissions, storage, and network separately before calling a path runnable.

Treat build manifests and setup hooks as executable code. Read them as text during orientation. Do not execute `setup.py`, package builds, install hooks, repository scripts, or container commands without separate authority.

When submodules or generated source are absent:

- record the declared path and missing state;
- identify which architecture or trace claims are limited;
- do not fetch or generate them implicitly; and
- do not imply that unavailable source was read.

When a documented path or symbol does not resolve:

1. Check whether it was renamed, moved, generated, conditional, or stale.
2. Use the current resolving path and symbol when found.
3. Record the discrepancy instead of silently rewriting project history.
4. Mark unresolved anchors as open questions.
5. Keep any issue report or contribution separately authorized.
