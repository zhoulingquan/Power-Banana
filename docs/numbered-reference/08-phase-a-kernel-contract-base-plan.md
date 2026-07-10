# Phase A Kernel Contract Base Implementation Plan

Status: Baseline Implemented; Reconstruction Reference

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

Current use: do not treat this document as the next active implementation step in the current working tree. The Phase A module set is present and covered by tests. Use this plan to understand the Phase A contract intent, audit the existing implementation, or rebuild Phase A in a fresh empty working tree.

**Goal:** Build the smallest durable runtime substrate: append-only records, artifact validation, and evaluation aggregation.

**Architecture:** Add focused modules around the existing prototype without changing tool execution or Agent orchestration. Phase A must create a tested contract base that later ToolGateway, Human Gate, audit, replay, and MVP wiring can depend on.

**Tech Stack:** Python 3.11+, standard library dataclasses/json/pathlib/unittest, existing `powerbanana` package, existing `python -m unittest` runner.

---

## Scope

Phase A implements:

- Runtime record model for governed durable records.
- Append-only Event Store behavior.
- Artifact Schema validation and immutable version rules.
- Evaluation Aggregation gate precedence.
- Targeted integration proof for record -> artifact -> aggregate.

Phase A does not implement:

- Context Bundle assembly.
- ToolGateway policy enforcement.
- Human Gate resumption.
- Recovery and audit export.
- Replay comparison engine.
- Agent orchestration changes.
- External network, write-back, Trunk scheduling, or parallel DAG execution.

## Contract Sources

Use these as the source of truth:

- `docs/powerbanana-current-design.md` Decision Brief.
- `docs/numbered-reference/02-scenario-agnostic-runtime-contract-design.md` sections: Blackboard Record Contract, Artifact Contract, Evaluation Contract, Error And Recovery Contract, Observability And Audit Contract.
- `docs/numbered-reference/04-scenario-agnostic-runtime-implementation-plan.md` for phase stop conditions.

## Files

Required files. In the current baseline these files already exist; create them only when rebuilding from scratch:

- `powerbanana/event_store.py` - runtime records, append-only store, superseding entries, projection snapshots, replay manifest/result records.
- `powerbanana/artifact_schemas.py` - artifact type definitions, required field validation, version immutability helpers, final-report citation checks.
- `powerbanana/evaluation_aggregation.py` - gate-action precedence, aggregate record builder, next-action mapping.
- `tests/test_event_store_replay.py` - Event Store and replay-manifest contract tests.
- `tests/test_artifact_schemas.py` - artifact schema and citation validation tests.
- `tests/test_evaluation_aggregation.py` - gate precedence and aggregate record tests.

Modify only if needed:

- `powerbanana/runtime_contracts.py` - reuse shared refs, metadata, lifecycle, or error classes if already present.
- `powerbanana/evaluation.py` - only if the existing gate-action enum/list needs `needs_more_evidence` for aggregation tests.

## Task A0: Baseline Inspection

- [ ] **Step A0.1: Inspect existing runtime and evaluation modules**

Run:

```powershell
rg -n "GateAction|gate_action|EvaluationResult|RuntimeContract|BananaBunch|BlackboardEntry|TaskBlackboard|artifact" powerbanana tests -S
```

Expected: Identify existing names to reuse. Do not edit files in this step.

- [ ] **Step A0.2: Run current focused regression baseline**

Run:

```powershell
python -m unittest discover -s tests
```

Expected: Record current pass/fail state before Phase A. If unrelated existing failures appear, note them before changing code.

## Task A1: Runtime Record Model

**Files:**
- Create: `powerbanana/event_store.py`
- Test: `tests/test_event_store_replay.py`

- [ ] **Step A1.1: Write failing record-shape tests**

Test these records can be constructed or validated with required metadata:

- `runtime_event`
- `blackboard_entry`
- `artifact_payload`
- `projection_snapshot`
- `replay_manifest`
- `replay_result`

Required metadata:

```text
schema_version
tenant_id
actor_id
correlation_id
causation_id
created_at
visibility
retention_class
```

Bunch-owned records also require `banana_bunch_id`.

Run:

```powershell
python -m unittest tests.test_event_store_replay -v
```

Expected during from-scratch reconstruction: FAIL because `powerbanana.event_store` has not provided the required model at this TDD step.

- [ ] **Step A1.2: Implement minimal record model**

Implement only enough to satisfy record-shape tests:

- A small dataclass or dict-based factory per record family.
- Validation for required shared metadata.
- Validation that Bunch-owned records include `banana_bunch_id`.
- Clear `ValueError` or local contract error when required fields are missing.

- [ ] **Step A1.3: Verify A1 tests pass**

Run:

```powershell
python -m unittest tests.test_event_store_replay -v
```

Expected: PASS for record-shape tests.

## Task A2: Append-Only Event Store

**Files:**
- Modify: `powerbanana/event_store.py`
- Extend: `tests/test_event_store_replay.py`

- [ ] **Step A2.1: Write failing append-only behavior tests**

Cover:

- Appending events preserves order.
- Appending Blackboard entries preserves order.
- Updating a used record in place is rejected.
- Corrections use a superseding entry that cites the original ref.
- Projection snapshots are rebuildable conveniences, not authoritative records.
- Trunk-scoped records reject raw business evidence payloads.

Run:

```powershell
python -m unittest tests.test_event_store_replay -v
```

Expected during from-scratch reconstruction: FAIL on missing store behavior.

- [ ] **Step A2.2: Implement local append-only store**

Implement an in-memory or local-file-neutral store suitable for contract tests:

- `append_event(record)`
- `append_entry(record)`
- `append_artifact_payload(record)`
- `append_projection_snapshot(record)`
- `append_replay_manifest(record)`
- `append_replay_result(record)`
- read methods by record family and Bunch id
- supersede helper that appends a new entry with `supersedes_ref`

Do not select a database in Phase A.

- [ ] **Step A2.3: Verify A2 tests pass**

Run:

```powershell
python -m unittest tests.test_event_store_replay -v
```

Expected: PASS for record-shape and append-only tests.

## Task A3: Artifact Schema Validator

**Files:**
- Create: `powerbanana/artifact_schemas.py`
- Test: `tests/test_artifact_schemas.py`

- [ ] **Step A3.1: Write failing artifact type tests**

Cover required fields for:

- `input_snapshot_artifact`
- `tool_result_artifact`
- `analysis_artifact`
- `metric_artifact`
- `evidence_artifact`
- `warning_artifact`
- `error_artifact`
- `report_draft_artifact`
- `final_report_artifact`

Run:

```powershell
python -m unittest tests.test_artifact_schemas -v
```

Expected during from-scratch reconstruction: FAIL because artifact schema validators have not been implemented at this TDD step.

- [ ] **Step A3.2: Write failing version and citation tests**

Cover:

- Artifact versions are immutable after evaluation.
- Corrected output creates a new version or `supersedes_ref`.
- Final reports may cite only evaluated artifacts, warnings, or limitations.
- Sensitive or large payloads require `content_ref` rather than inline payload.

Run:

```powershell
python -m unittest tests.test_artifact_schemas -v
```

Expected during from-scratch reconstruction: FAIL on missing validation behavior.

- [ ] **Step A3.3: Implement artifact validators**

Implement focused helpers:

- artifact type registry with required field sets
- `validate_artifact(record)`
- `validate_version_transition(previous, next)`
- `validate_final_report_citations(report, evaluated_refs, warning_refs, limitation_refs)`

Keep this module independent from ToolGateway and Agent orchestration.

- [ ] **Step A3.4: Verify A3 tests pass**

Run:

```powershell
python -m unittest tests.test_artifact_schemas -v
```

Expected: PASS.

## Task A4: Evaluation Aggregation

**Files:**
- Create: `powerbanana/evaluation_aggregation.py`
- Test: `tests/test_evaluation_aggregation.py`
- Modify if needed: `powerbanana/evaluation.py`

- [ ] **Step A4.1: Write failing gate precedence tests**

Gate action precedence must be:

```text
block > human_review > needs_clarification > needs_more_evidence > return_partial > pass_with_warning > pass
```

Run:

```powershell
python -m unittest tests.test_evaluation_aggregation -v
```

Expected during from-scratch reconstruction: FAIL because the aggregation module has not been implemented at this TDD step.

- [ ] **Step A4.2: Write failing aggregate record tests**

Aggregate records must include:

- `aggregate_id`
- `banana_bunch_id`
- `stage`
- `evaluation_contract_ref`
- `input_evaluation_refs`
- `strongest_gate_action`
- `blocking_reasons`
- `warning_refs`
- `next_runtime_action`
- `created_at`

Cover that blocking baseline checks cannot be downgraded, and warnings continue only when warning refs are preserved.

- [ ] **Step A4.3: Implement aggregation helpers**

Implement:

- `strongest_gate_action(actions)`
- `aggregate_evaluations(stage, evaluation_contract_ref, evaluation_results)`
- `next_runtime_action(strongest_gate_action)`

Do not wire this into full Agent execution in Phase A unless a tiny compatibility change is required for tests.

- [ ] **Step A4.4: Verify A4 tests pass**

Run:

```powershell
python -m unittest tests.test_evaluation_aggregation -v
```

Expected: PASS.

## Task A5: Phase A Integration Verification

**Files:**
- Extend: `tests/test_event_store_replay.py`
- Extend: `tests/test_artifact_schemas.py`
- Extend: `tests/test_evaluation_aggregation.py`

- [ ] **Step A5.1: Write a minimal contract integration test**

Prove this path without touching ToolGateway or Agent orchestration:

```text
create Bunch-owned runtime event
-> append artifact payload metadata
-> validate metric artifact
-> create two evaluation result records
-> aggregate strongest gate action
-> append evaluation_aggregate blackboard entry
```

Run:

```powershell
python -m unittest tests.test_event_store_replay tests.test_artifact_schemas tests.test_evaluation_aggregation -v
```

Expected: PASS after implementation.

- [ ] **Step A5.2: Verify forbidden capability boundary**

Run:

```powershell
rg -n "external_network_with_gate|write_with_gate|max_running_bunches|parallel" powerbanana tests -S
```

Expected: Terms may appear in contract constants or negative tests only. No Phase A runtime path should enable network, write-back, Trunk multi-Bunch scheduling, or parallel DAG execution.

- [ ] **Step A5.3: Run full regression after Phase A**

Run:

```powershell
python -m unittest discover -s tests
```

Expected: PASS, or report any pre-existing unrelated failures separately.


## Phase A Test Skeletons

Use these skeletons as the starting point for Phase A tests. Keep function and class names stable while implementing the matching modules.

### `tests/test_event_store_replay.py`

```python
import unittest

from powerbanana.event_store import (
    EventStore,
    make_artifact_payload,
    make_blackboard_entry,
    make_projection_snapshot,
    make_replay_manifest,
    make_replay_result,
    make_runtime_event,
    validate_record,
)


def base_metadata(**overrides):
    data = {
        "schema_version": "0.1.0",
        "tenant_id": "tenant_default",
        "actor_id": "actor://tenant_default/system_component/runtime",
        "correlation_id": "corr_001",
        "causation_id": "cause_001",
        "created_at": "2026-06-19T00:00:00Z",
        "visibility": "bunch_private",
        "retention_class": "runtime_audit",
    }
    data.update(overrides)
    return data


class EventStoreRecordTests(unittest.TestCase):
    def test_runtime_event_requires_shared_metadata(self):
        record = make_runtime_event(
            event_id="event_001",
            event_type="bunch.created",
            payload={"banana_bunch_id": "banana_bunch_001"},
            **base_metadata(banana_bunch_id="banana_bunch_001"),
        )
        self.assertEqual(record["record_family"], "runtime_event")
        self.assertEqual(record["banana_bunch_id"], "banana_bunch_001")

    def test_missing_metadata_is_rejected(self):
        record = make_runtime_event(
            event_id="event_001",
            event_type="bunch.created",
            payload={},
            **base_metadata(),
        )
        del record["tenant_id"]
        with self.assertRaises(ValueError):
            validate_record(record)

    def test_bunch_owned_entry_requires_bunch_id(self):
        with self.assertRaises(ValueError):
            make_blackboard_entry(
                entry_id="entry_001",
                entry_type="evaluation_aggregate",
                payload={},
                **base_metadata(),
            )


class EventStoreAppendOnlyTests(unittest.TestCase):
    def test_events_are_append_only_and_ordered(self):
        store = EventStore()
        first = make_runtime_event(
            event_id="event_001",
            event_type="bunch.created",
            payload={},
            **base_metadata(banana_bunch_id="banana_bunch_001"),
        )
        second = make_runtime_event(
            event_id="event_002",
            event_type="bunch.plan_frozen",
            payload={},
            **base_metadata(banana_bunch_id="banana_bunch_001", causation_id="event_001"),
        )
        store.append_event(first)
        store.append_event(second)
        self.assertEqual([event["event_id"] for event in store.events("banana_bunch_001")], ["event_001", "event_002"])

    def test_duplicate_record_id_is_rejected(self):
        store = EventStore()
        event = make_runtime_event(
            event_id="event_001",
            event_type="bunch.created",
            payload={},
            **base_metadata(banana_bunch_id="banana_bunch_001"),
        )
        store.append_event(event)
        with self.assertRaises(ValueError):
            store.append_event(event)

    def test_superseding_entry_preserves_original(self):
        store = EventStore()
        original = make_blackboard_entry(
            entry_id="entry_001",
            entry_type="artifact_metadata",
            payload={"artifact_ref": "artifact://banana_bunch_001/metric_result/1"},
            **base_metadata(banana_bunch_id="banana_bunch_001"),
        )
        replacement = make_blackboard_entry(
            entry_id="entry_002",
            entry_type="artifact_metadata",
            payload={"artifact_ref": "artifact://banana_bunch_001/metric_result/2"},
            supersedes_ref="bunch-blackboard://banana_bunch_001/entries/entry_001",
            **base_metadata(banana_bunch_id="banana_bunch_001", causation_id="entry_001"),
        )
        store.append_entry(original)
        store.append_entry(replacement)
        self.assertEqual(len(store.entries("banana_bunch_001")), 2)
        self.assertEqual(store.entries("banana_bunch_001")[1]["supersedes_ref"], "bunch-blackboard://banana_bunch_001/entries/entry_001")

    def test_trunk_record_rejects_raw_business_payload(self):
        store = EventStore()
        trunk_entry = make_blackboard_entry(
            entry_id="entry_001",
            entry_type="trunk_summary",
            payload={"raw_rows": [{"customer": "private"}]},
            scope="trunk",
            **base_metadata(visibility="trunk_status"),
        )
        with self.assertRaises(ValueError):
            store.append_entry(trunk_entry)


class ReplayRecordTests(unittest.TestCase):
    def test_replay_records_can_be_appended(self):
        store = EventStore()
        manifest = make_replay_manifest(
            replay_id="replay_001",
            source_refs=["bunch-blackboard://banana_bunch_001/events/event_001"],
            expected_terminal_state="completed",
            **base_metadata(banana_bunch_id="banana_bunch_001"),
        )
        result = make_replay_result(
            replay_result_id="replay_result_001",
            replay_ref="bunch-blackboard://banana_bunch_001/replay_manifests/replay_001",
            matched=True,
            warnings=[],
            **base_metadata(banana_bunch_id="banana_bunch_001", causation_id="replay_001"),
        )
        store.append_replay_manifest(manifest)
        store.append_replay_result(result)
        self.assertEqual(store.replay_results("banana_bunch_001")[0]["matched"], True)
```

### `tests/test_artifact_schemas.py`

```python
import unittest

from powerbanana.artifact_schemas import (
    validate_artifact,
    validate_final_report_citations,
    validate_version_transition,
)


def artifact(**overrides):
    data = {
        "schema_version": "0.1.0",
        "artifact_id": "metric_result",
        "artifact_version": 1,
        "artifact_type": "metric_artifact",
        "banana_bunch_id": "banana_bunch_001",
        "artifact_schema_ref": "artifact-schema://metric_artifact@0.1.0",
        "producer_ref": "skill://compute_grouped_metric@0.1.0",
        "task_ref": "bunch-blackboard://banana_bunch_001/tasks/bunch_task_001",
        "input_refs": ["artifact://banana_bunch_001/input_snapshot/1"],
        "evidence_refs": ["artifact://banana_bunch_001/input_snapshot/1"],
        "content_ref": "bunch-blackboard://banana_bunch_001/artifact_payloads/metric_result_v1",
        "confidence": "high",
        "limitations": [],
        "warnings": [],
        "formula": "sum(revenue) by channel",
        "group_by_fields": ["channel"],
        "created_at": "2026-06-19T00:00:00Z",
    }
    data.update(overrides)
    return data


class ArtifactSchemaTests(unittest.TestCase):
    def test_metric_artifact_with_required_fields_passes(self):
        validate_artifact(artifact())

    def test_missing_required_type_field_is_rejected(self):
        record = artifact()
        del record["formula"]
        with self.assertRaises(ValueError):
            validate_artifact(record)

    def test_inline_sensitive_payload_is_rejected(self):
        record = artifact(
            sensitivity_label="restricted",
            inline_payload={"rows": [{"customer": "private"}]},
            content_ref=None,
        )
        with self.assertRaises(ValueError):
            validate_artifact(record)

    def test_version_transition_requires_new_version_or_supersedes_ref(self):
        previous = artifact(artifact_version=1, evaluation_state="accepted")
        replacement = artifact(artifact_version=1, evaluation_state="draft")
        with self.assertRaises(ValueError):
            validate_version_transition(previous, replacement)

    def test_final_report_citations_must_be_evaluated_or_warning_or_limitation(self):
        report = artifact(
            artifact_id="final_report",
            artifact_type="final_report_artifact",
            artifact_schema_ref="artifact-schema://final_report_artifact@0.1.0",
            final_answer="Channel A has the highest revenue.",
            evaluated_artifact_refs=["artifact://banana_bunch_001/metric_result/1"],
            evaluation_summary={"strongest_gate_action": "pass"},
            cited_artifact_refs=["artifact://banana_bunch_001/unknown/1"],
        )
        with self.assertRaises(ValueError):
            validate_final_report_citations(
                report,
                evaluated_refs={"artifact://banana_bunch_001/metric_result/1"},
                warning_refs=set(),
                limitation_refs=set(),
            )
```

### `tests/test_evaluation_aggregation.py`

```python
import unittest

from powerbanana.evaluation_aggregation import (
    aggregate_evaluations,
    next_runtime_action,
    strongest_gate_action,
)


def evaluation(evaluation_id, gate_action, warnings=None, blocking=None):
    return {
        "evaluation_ref": f"evaluation://banana_bunch_001/{evaluation_id}",
        "gate_action": gate_action,
        "warning_refs": warnings or [],
        "blocking_reasons": blocking or [],
    }


class EvaluationAggregationTests(unittest.TestCase):
    def test_gate_precedence_selects_strongest_action(self):
        action = strongest_gate_action(["pass", "return_partial", "human_review", "pass_with_warning"])
        self.assertEqual(action, "human_review")

    def test_blocking_baseline_cannot_be_downgraded(self):
        aggregate = aggregate_evaluations(
            stage="artifact",
            banana_bunch_id="banana_bunch_001",
            evaluation_contract_ref="evaluation-contract://sales_channel_analysis_eval@0.1.0",
            evaluation_results=[
                evaluation("eval_001", "block", blocking=["missing_evidence"]),
                evaluation("eval_002", "pass"),
            ],
        )
        self.assertEqual(aggregate["strongest_gate_action"], "block")
        self.assertEqual(aggregate["next_runtime_action"], "block_bunch")
        self.assertEqual(aggregate["blocking_reasons"], ["missing_evidence"])

    def test_warning_continuation_preserves_warning_refs(self):
        aggregate = aggregate_evaluations(
            stage="artifact",
            banana_bunch_id="banana_bunch_001",
            evaluation_contract_ref="evaluation-contract://sales_channel_analysis_eval@0.1.0",
            evaluation_results=[evaluation("eval_001", "pass_with_warning", warnings=["artifact://banana_bunch_001/warning/1"])],
        )
        self.assertEqual(aggregate["strongest_gate_action"], "pass_with_warning")
        self.assertEqual(aggregate["warning_refs"], ["artifact://banana_bunch_001/warning/1"])

    def test_next_runtime_action_mapping(self):
        self.assertEqual(next_runtime_action("needs_more_evidence"), "create_follow_up_task")
        self.assertEqual(next_runtime_action("needs_clarification"), "open_user_gate")
        self.assertEqual(next_runtime_action("human_review"), "open_reviewer_gate")
```

### Phase A Integration Test Skeleton

Add this test after A1-A4 pass:

```python
def test_record_artifact_and_aggregate_flow(self):
    store = EventStore()
    event = make_runtime_event(
        event_id="event_001",
        event_type="artifact.created",
        payload={"artifact_ref": "artifact://banana_bunch_001/metric_result/1"},
        **base_metadata(banana_bunch_id="banana_bunch_001"),
    )
    store.append_event(event)

    metric_artifact = artifact()
    validate_artifact(metric_artifact)

    aggregate = aggregate_evaluations(
        stage="artifact",
        banana_bunch_id="banana_bunch_001",
        evaluation_contract_ref="evaluation-contract://sales_channel_analysis_eval@0.1.0",
        evaluation_results=[evaluation("eval_001", "pass"), evaluation("eval_002", "pass_with_warning", warnings=["artifact://banana_bunch_001/warning/1"])],
    )

    entry = make_blackboard_entry(
        entry_id="entry_001",
        entry_type="evaluation_aggregate",
        payload=aggregate,
        **base_metadata(banana_bunch_id="banana_bunch_001", causation_id="event_001"),
    )
    store.append_entry(entry)
    self.assertEqual(store.entries("banana_bunch_001")[0]["payload"]["strongest_gate_action"], "pass_with_warning")
```

## Phase A Stop Condition

Phase A is complete only when:

- `tests.test_event_store_replay` passes.
- `tests.test_artifact_schemas` passes.
- `tests.test_evaluation_aggregation` passes.
- Full regression has been run and reviewed.
- No Phase B/C capability has been enabled.
- `04-scenario-agnostic-runtime-implementation-plan.md` still points to Phase B as the next package.

## Self-Review Checklist

- [ ] Event Store records match the normative record family contract.
- [ ] Artifact validators cover all artifact types required by `02`.
- [ ] Evaluation aggregation preserves strongest gate action and warnings.
- [ ] Phase A tests do not require ToolGateway, Human Gate, Replay, or Agent orchestration wiring.
- [ ] No broad refactor was introduced.
