# Phase C Single-Bunch MVP Implementation Plan

Status: Baseline Implemented; Reconstruction Reference

> **For agentic workers:** In the current working tree, do not treat this as the next active implementation step. Phase C Single-Bunch MVP behavior is present and locally runnable. Use this phase plan for scope, audit, or from-scratch reconstruction, and use `11-agent-ready-project-build-plan.md` for current continuation work.

**Goal:** Prove one governed Banana Bunch path end to end using the reference fixture while keeping the fixture non-production-selectable.

**Architecture:** Wire the Phase A contract base and Phase B governed execution shell into the smallest compatible Agent path. The MVP proves lifecycle, evidence, evaluation, gates, checkpoint, report, and replay without Banana Trunk scheduling.

**Tech Stack:** Python 3.11+, standard library dataclasses/json/pathlib/unittest, existing `powerbanana` modules.

---


## Execution Gate

This phase is already represented in the current baseline. The task-level reconstruction details are captured in `11-agent-ready-project-build-plan.md` Tasks 9-10.

When rebuilding from scratch, Phase C implementation may start only after:

- Phase A stop condition passes.
- Phase B stop condition passes.
- The reference Scenario Pack fixture remains non-production-selectable.
- Phase B exposes helpers matching `11-agent-ready-project-build-plan.md` Tasks 4-8.5, or any intentional divergence is documented before Phase C begins.

The Phase C handoff includes these concrete sections in `11-agent-ready-project-build-plan.md`:

| Required Section | Purpose |
|---|---|
| Test skeleton for `tests/test_single_bunch_mvp_slice.py` | Full governed path from Bunch creation to terminal report/replay. |
| Scenario binding tests | Reference Scenario Pack and Evaluation Contract are pinned and non-production-selectable. |
| Report citation tests | Draft/final reports cite evaluated artifacts, warnings, and limitations. |
| Checkpoint and replay tests | Lifecycle transitions write refs-only checkpoints and terminal state can be rebuilt from durable records. |
| Promotion guard tests | Reference fixture success does not activate a production scenario. |

Do not implement Phase C from the outline table alone; implement from Tasks 9-10 in `11-agent-ready-project-build-plan.md`.

## Prerequisites

- Phase A stop condition passes.
- Phase B stop condition passes.
- Reference fixture remains `reference` or otherwise non-production-selectable.

## Scope

Phase C implements the Single-Bunch MVP flow:

```text
create Banana Bunch
-> bind reference Scenario Pack and Evaluation Contract
-> build trust-labeled Context Bundle
-> Planner produces candidate plan
-> Evaluation Runner validates planner stage
-> freeze plan and enter ready
-> execute through read/compute-only ToolGateway path
-> write artifacts
-> aggregate evaluations
-> assemble report_draft_artifact
-> final evaluation
-> publish final_report_artifact or partial/block outcome
-> checkpoint state transitions
-> export final_report.json, replay_manifest.json, and replay_result.json
-> replay terminal outcome from durable records
```

Phase C does not implement:

- Production Scenario Pack selection.
- Banana Trunk scheduling.
- Parallel DAG execution.
- External write-back.
- Network tools.
- Long-term memory governance.

## Task Outline

| Task | Output | Targeted Test |
|---|---|---|
| C1 Bunch Creation And Binding | Reference Scenario Pack and Evaluation Contract pinned to Bunch identity. | `tests/test_single_bunch_mvp_slice.py` |
| C2 Governed Execution Wiring | Existing reference fixture executes through governed refs and read/compute-only policy. | `tests/test_single_bunch_mvp_slice.py` |
| C3 Report And Final Evaluation | `report_draft_artifact` and `final_report_artifact` cite evaluated artifacts. | `tests/test_single_bunch_mvp_slice.py` |
| C4 Checkpoint And Replay Proof | Lifecycle checkpoints are refs-only and terminal outcome can be replayed from durable records. | `tests/test_single_bunch_mvp_slice.py`, `tests/test_event_store_replay.py`, `tests/test_checkpoints.py` |
| C5 Promotion Readiness Guard | Reference scenario remains non-production-selectable. | scenario fixture tests |

## Stop Condition

Phase C is complete only when:

```powershell
python -m unittest tests.test_single_bunch_mvp_slice tests.test_event_store_replay tests.test_checkpoints -v
python -m unittest discover -s tests
rg -n "sales_channel_analysis|planner_selectable|status" powerbanana/scenarios tests -S
```

Expected:

- MVP and replay tests pass.
- `runs/<banana_bunch_id>/event_store.jsonl`, `final_report.json`, `replay_manifest.json`, and `replay_result.json` are generated.
- Full regression passes, or pre-existing unrelated failures are documented.
- `sales_channel_analysis` remains reference or non-production-selectable.

## After Phase C

Only after Phase C passes should the project revisit:

- First production Scenario Pack selection.
- Banana Trunk scheduling.
- Cross-Bunch coordination.
- Production retention policy enforcement.
- External write-back or network tools.
