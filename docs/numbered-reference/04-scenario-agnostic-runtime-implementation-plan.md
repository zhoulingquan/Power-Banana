# Scenario-Agnostic Runtime Implementation Roadmap

> **For agentic workers:** continue from the current runnable MVP baseline unless the user explicitly asks for a from-scratch rebuild. Use `11-agent-ready-project-build-plan.md` as the handoff entry, then use `08`, `09`, and `10` as phase-history and reconstruction references.

**Goal:** Coordinate continued scenario-agnostic runtime work while preserving the current PowerBanana Single-Bunch MVP and the v0.1 data-analysis behavior as a reference fixture.

**Architecture:** Keep this document as a compact implementation index. Phase-specific intent lives in `08`, `09`, and `10`; concrete agent-ready continuation and reconstruction steps live in `11-agent-ready-project-build-plan.md`.

**Tech Stack:** Python 3.11+, standard library dataclasses/json/csv/argparse/pathlib/unittest, target `powerbanana` modules, `python -m unittest discover -s tests` test runner.

---

## Scope

This roadmap covers the current MVP baseline and the next continuation sequence after the design cleanup:

- Runtime identity and refs.
- Scenario Pack and Evaluation Contract schema compatibility.
- Reference fixture preservation.
- Banana Bunch checkpoint and contract-driven evaluation compatibility.
- Phase A kernel contract base baseline.
- Phase B governed execution shell baseline.
- Phase C Single-Bunch MVP proof baseline.
- Continuation hardening after the runnable MVP.

This roadmap does not implement:

- Banana Trunk queue scheduling.
- Parallel DAG execution.
- External write-back tools.
- Network tools.
- First production scenario selection.
- Long-term memory governance.
- Database or multi-file analysis.

## Active Implementation Packages

| Package | File | Status | Stop Condition |
|---|---|---|---|
| Phase A. Kernel contract base | `08-phase-a-kernel-contract-base-plan.md` | Baseline implemented | Event Store, Artifact Schema, and Evaluation Aggregation targeted tests pass. |
| Phase B. Governed execution shell | `09-phase-b-governed-execution-shell-plan.md` plus `11-agent-ready-project-build-plan.md` Tasks 4-8.5 | Baseline implemented | Context Bundle, read/compute-only ToolGateway, Human Gate, Recovery, Audit, Checkpoint, and Replay tests pass. |
| Phase C. Single-Bunch MVP | `10-phase-c-single-bunch-mvp-plan.md` plus `11-agent-ready-project-build-plan.md` Tasks 9-10 | Baseline implemented | Reference fixture proves the governed single-Bunch path and remains non-production-selectable. |
| Continuation hardening | `11-agent-ready-project-build-plan.md` Current Baseline and Continuation sections | Next continuation package | Documentation state, exception paths, run artifact governance, and completion gates are synchronized and verified. |

## Migration Stage Mapping

| Migration Stage From `03` | Implementation Package | Notes |
|---|---|---|
| Stage 1. Runtime kernel | Phase A plus existing compatibility work | Stabilize runtime records, refs, lifecycle, evidence, and evaluation aggregation. |
| Stage 2. Contract schema and linter | Phase A prerequisite and future hardening | Scenario/Evaluation contracts remain governed by `02`; Phase A should not invent new shapes. |
| Stage 3. Reference fixture | Phase C integration input | The data-analysis fixture stays `reference`, not production-selectable. |
| Stage 4. Runtime identity and refs | Phase A prerequisite | Use existing `BananaBunchIdentity`/ref-builder direction before adding durable records. |
| Stage 5. Minimal checkpoint writer | Phase B and Phase C | Phase B defines refs-only checkpoint helpers; Phase C writes checkpoints for lifecycle transitions. |
| Stage 6. Contract-driven evaluation | Phase A and Phase B | Phase A handles aggregation; Phase B wires governed decisions into execution shell. |
| Stage 7. Durable Blackboard/Event store | Phase A | Primary Phase A output. |
| Stage 8. First production scenario selection | After Phase C | Keep as promotion readiness only; do not select a scenario in this pass. |
| Stage 9. Banana Trunk scheduling | Out of scope | Requires stable single-Bunch MVP first. |

## Current Execution Rule

Continue from the existing MVP baseline. Before changing behavior, run:

```powershell
python -m unittest discover -s tests
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected: tests pass, CLI returns `lifecycle_state=completed`, and the final answer names `email`.

Only use the old Phase A -> Phase B -> Phase C sequence when rebuilding in a new empty working tree or when explicitly requested. In that mode:

- Do not begin Phase B until Phase A stop conditions pass.
- Do not begin Phase C until Phase A and Phase B stop conditions pass.
- Keep the reference fixture non-production-selectable throughout.
- Do not enable external network, write-back, Trunk scheduling, or parallel DAG behavior.

For normal continuation work, the next allowed work is hardening: unsupported-input outcomes, recovery/audit coverage, run artifact policy, documentation synchronization, and future scenario readiness. Do not add product features merely to resolve ambiguity.

## Implementation Package Rules

Each phase plan should:

- List exact files to create or modify.
- Keep tests targeted to the phase.
- Avoid broad refactors.
- Use existing code patterns where possible.
- Keep compatibility with the current data-analysis reference fixture.
- Include verification commands and expected results.

## Verification Commands

Run these after changing implementation package docs:

```powershell
rg -n "Phase A|Phase B|Phase C|08-phase-a|09-phase-b|10-phase-c" docs -g "*.md"
rg -n "implementation directories are [a]bsent|Phase A.*Implement [n]ext|Phase A.*Execute [n]ext|Start with Phase [A]|where implementation files are [a]bsent|do not exist [y]et" docs -S
rg -n "T[B]D|T[O]DO|place-holder|un-clear" docs -g "*.md"
```

Run these after implementation work begins:

```powershell
python -m unittest discover -s tests
python -m unittest tests.test_event_store_replay tests.test_artifact_schemas tests.test_evaluation_aggregation -v
```

## Reading Order

1. `docs/powerbanana-current-design.md` Decision Brief.
2. `docs/numbered-reference/02-scenario-agnostic-runtime-contract-design.md` for normative contracts.
3. `docs/numbered-reference/03-scenario-agnostic-runtime-migration-design.md` for migration route.
4. This roadmap.
5. `docs/numbered-reference/11-agent-ready-project-build-plan.md` for current baseline, continuation work, exact files, tests, CLI, commands, and final acceptance.
6. `docs/numbered-reference/08-phase-a-kernel-contract-base-plan.md`, `09-phase-b-governed-execution-shell-plan.md`, and `10-phase-c-single-bunch-mvp-plan.md` when reconstructing phase history or rebuilding from scratch.
