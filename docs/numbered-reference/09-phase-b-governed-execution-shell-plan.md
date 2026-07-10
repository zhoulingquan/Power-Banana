# Phase B Governed Execution Shell Implementation Plan

Status: Baseline Implemented; Reconstruction Reference

> **For agentic workers:** In the current working tree, do not treat this as the next active implementation step. Phase B baseline modules are present and covered by tests. Use this phase plan for scope, audit, or from-scratch reconstruction, and use `11-agent-ready-project-build-plan.md` for current continuation work.

**Goal:** Add the governed execution shell around the Phase A contract base: Context Bundles, read/compute-only ToolGateway policy, Human Gate records, Recovery, Audit, Checkpoints, and Replay.

**Architecture:** Build on Phase A durable records and validators. Keep the reference fixture compatible, but route new execution-shell behavior through explicit policy and auditable records.

**Tech Stack:** Python 3.11+, standard library dataclasses/json/pathlib/unittest, existing `powerbanana` modules.

---


## Execution Gate

This phase is already represented in the current baseline. The task-level reconstruction details are captured in `11-agent-ready-project-build-plan.md` Tasks 4-8.5.

When rebuilding from scratch, Phase B implementation may start only after:

- Phase A targeted tests pass.
- Phase A full regression has been reviewed.
- Phase A module names and public helper APIs match `11-agent-ready-project-build-plan.md` Tasks 1-3, or any intentional divergence is documented before Phase B begins.
- The current roadmap explicitly permits reconstruction instead of continuation.

The Phase B handoff includes these concrete sections in `11-agent-ready-project-build-plan.md`:

| Required Section | Purpose |
|---|---|
| Test skeletons for `tests/test_context_bundle.py` | Context Bundle labels, allowed refs, trust isolation. |
| Test skeletons for `tests/test_tool_policy.py` | Read/compute-only policy, ref validation, lock rejection, forbidden write/network paths. |
| Test skeletons for `tests/test_human_gates.py` | Gate lifecycle, decision refs, non-mutating decisions. |
| Test skeletons for `tests/test_recovery_audit.py` | Attempt records, retry budget, audit fields, retention labels. |
| Replay extension tests | Manifest/result behavior over Phase A Event Store records. |
| Checkpoint tests | Refs-only lifecycle checkpoint records and transition validation. |

Do not implement Phase B from the outline table alone; implement from Tasks 4-8.5 in `11-agent-ready-project-build-plan.md`.

## Prerequisites

- Phase A targeted tests pass.
- Full regression has been run after Phase A.
- No external network, write-back, Trunk scheduling, or parallel DAG path is enabled.

## Scope

Phase B implements:

- Trust-labeled Context Bundle assembly.
- Read/compute-only ToolGateway policy models.
- Human Gate lifecycle and decision refs.
- Attempt records and recovery mapping.
- Audit trace fields and retention profile labels.
- Refs-only checkpoint records for lifecycle continuity.
- Deterministic replay manifests and replay-result comparison that does not call external tools.

Phase B does not implement:

- Single-Bunch MVP orchestration.
- First production Scenario Pack selection.
- Write tools or network tools.
- Product UI for gate prompts.
- Real retention deletion schedules.

## Task Outline

| Task | Output | Targeted Test |
|---|---|---|
| B1 Context Bundle | `powerbanana/context_bundle.py` | `tests/test_context_bundle.py` |
| B2 ToolGateway Policy | `powerbanana/tool_policy.py` | `tests/test_tool_policy.py` |
| B3 Human Gates | `powerbanana/human_gates.py` | `tests/test_human_gates.py` |
| B4 Recovery And Audit | `powerbanana/recovery.py`, `powerbanana/audit.py` | `tests/test_recovery_audit.py` |
| B5 Replay Contracts | `powerbanana/replay.py` | extended `tests/test_event_store_replay.py` |
| B6 Checkpoints | `powerbanana/checkpoints.py` | `tests/test_checkpoints.py` |

## Stop Condition

Phase B is complete only when:

```powershell
python -m unittest tests.test_context_bundle tests.test_tool_policy tests.test_human_gates tests.test_recovery_audit tests.test_event_store_replay tests.test_checkpoints -v
python -m unittest discover -s tests
```

Expected: PASS, or pre-existing unrelated failures are documented.

## Notes For Later Detailing

When this plan is expanded, preserve the Phase A rule: write failing targeted tests first, implement the smallest contract behavior second, then run targeted tests and full regression.
