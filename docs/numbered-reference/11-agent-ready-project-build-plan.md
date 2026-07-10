# Agent-Ready Project Build Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Preserve and extend the current local, tested, directly runnable Power Banana Single-Bunch MVP. Use this plan either to continue hardening the existing implementation or, only when explicitly requested, to rebuild the MVP from an empty working tree.

**Architecture:** Maintain a small Python package whose runtime kernel owns refs, records, events, artifacts, evaluation aggregation, Context Bundles, ToolGateway policy, Human Gates, recovery, audit, replay, and one governed reference Scenario Pack. Keep the implementation local-first, deterministic, and standard-library only so another agent can build, verify, or rebuild it without external services.

**Tech Stack:** Python 3.11+, standard library `dataclasses`, `json`, `csv`, `argparse`, `pathlib`, `unittest`; package name `powerbanana`; test runner `python -m unittest`.

---

## Implementation Status

Status: Agent-Ready Continuation And Reconstruction Plan  
Current working tree state: implementation directories are present. The local baseline includes `powerbanana/`, `tests/`, `samples/`, and generated `runs/` outputs.  
Delivery mode: continue from the verified MVP baseline unless the user explicitly requests a from-scratch rebuild.

Fresh baseline verification as of 2026-06-23:

```powershell
python -m unittest discover -s tests
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected current result:

```text
Ran 53 tests ... OK
banana_bunch_id=banana_bunch_001
lifecycle_state=completed
final_report_ref=artifact://banana_bunch_001/final_report/1
final_answer=Email has the highest revenue at 1500.
run_dir=runs\banana_bunch_001
```

## Supported Handoff Paths

Normal continuation path:

1. Read `docs/powerbanana-current-design.md`, `02-scenario-agnostic-runtime-contract-design.md`, this file, and the module/test matrix below.
2. Run the baseline verification commands before editing behavior.
3. Preserve all non-negotiable boundaries.
4. Implement only the requested hardening or extension.
5. Update tests, docs, and acceptance commands in the same change.

From-scratch reconstruction path:

1. Use Tasks 0-11 below in order.
2. Treat "Create" instructions as applicable only when the target file is absent.
3. Preserve the same public APIs, record shapes, CLI behavior, and tests as the current baseline.
4. Do not overwrite an existing implementation unless the user explicitly requested a rebuild.

## Agent Handoff Standard

This plan is complete only if another implementation agent can continue or rebuild the project without inventing runtime behavior.

Implementation agents must be able to answer these questions from this document alone:

- Which files must be created.
- Which public functions and classes each file exposes.
- Which records each module may write.
- Which refs, metadata fields, states, and gate actions are valid.
- Which errors are raised for contract, permission, tool, evaluation, and runtime failures.
- Which tests prove the behavior.
- Which local commands verify the final runnable path.
- Which existing files form the current baseline.
- Which gaps are next and which are intentionally out of scope.

If an implementation choice is not specified here, choose the narrowest deterministic local behavior that satisfies the tests and the normative contracts in `02-scenario-agnostic-runtime-contract-design.md`. Do not add product features to resolve ambiguity.

If documentation and code disagree, stop and update the design baseline or ask for direction before implementing new behavior. The current verified implementation is the working baseline; normative contracts still control durable record shapes, refs, state machines, and safety boundaries.

## Confirmed Product Decisions

- First production-level scenario direction: governed data processing.
- The current `sales_channel_analysis` fixture remains `reference` and must not become production-selectable directly.
- Unsupported questions default to `needs_clarification` so the user can decide whether to narrow, clarify, or cancel.
- Approved deployment path: `local_reference -> developer_sandbox -> pilot_tenant`; `production_tenant` is deferred.
- Raw evidence is not exported by default. Reviewer or auditor access requires role permission, actor ref, purpose, related Bunch ref, and audit record.
- Scenario Promotion approval should use actor refs and role assignments. Pilot promotion requires `business_owner` and `technical_owner`; production promotion should also require `governance_reviewer`.

## Next Implementation Contract

Use [Developer Sandbox Implementation Contract](12-developer-sandbox-implementation-contract.md) for the next hardening target after the current `local_reference` baseline. It defines the accepted `developer_sandbox` scope: mock/local fixtures only, single `tenant_sandbox`, fixed actor fixtures, config-file entry, structured `PolicyDecision`, record-only approval and notification tasks, partially enforced operator controls, redacted raw evidence access, metrics summaries, reference workflow failure sequences, and sandbox readiness tests.

Use [Developer Sandbox Implementation Plan](13-developer-sandbox-implementation-plan.md) for the ordered execution path. The plan breaks the contract into phases: baseline verification, sandbox config, actor registry, policy engine, operator controls, raw evidence access, sandbox metrics, readiness CLI, and failure sequence E2E tests.

Do not implement pilot tenant or production tenant behavior while executing that contract. Real identity, notification, secrets, database, network connector, multi-tenant lifecycle, production SLO, and enterprise incident response work remains out of scope until a later approved design.

## Enterprise Platform Architecture Guardrails

Continuation agents must preserve Power Banana as a platform made of separable operating planes:

- Control Plane: tenant config, actor/role refs, scenario registry, promotion state, admission, scheduling policy, and deployment profile.
- Execution Plane: Banana Bunch lifecycle, Planner orchestration, Sub-Agent/Skill coordination, attempt execution, evaluator invocation, and state transitions.
- Evidence Plane: append-only Event Store, Blackboards, artifacts, source snapshots, checkpoints, replay manifests, audit refs, and retention metadata.
- Governance Plane: Evaluation Contracts, Human Gates, permission checks, gate aggregation, approval tasks, scenario promotion review, and policy decisions.
- Integration Plane: ToolGateway adapters, connectors, identity bridge, notification bridge, secrets broker, and external-service policy wrappers.
- Operations Plane: observability, operator actions, locks/leases, backpressure, pause/resume/disable/quarantine controls, runbooks, and audit export procedures.

Implementation guardrails:

- Plane crossings use durable refs, events, decision records, or artifact refs. Do not use hidden process memory as an inter-plane contract.
- Do not put raw business evidence in Control Plane, Operations Plane, Context Bundle metadata, audit summaries, final reports, or Trunk records by default.
- Do not publish a final answer before required artifact refs, Evaluation aggregate refs, and final-report refs are durable.
- Do not retry tool, sub-agent, or operator work without an idempotency key or proof that the operation is read-only.
- Do not resume from arbitrary runtime memory. Resume from accepted events and the latest valid checkpoint only.
- Do not expose raw tools directly to agents. All external file, connector, identity, notification, or future network access goes through ToolGateway or Integration Plane policy.
- Do not let replay call tools, LLMs, external services, or hidden state. Replay verifies durable records only.
- Do not let operations controls rewrite business claims, artifacts, Evaluation results, or Human Gate decisions.

## Data Processing Scenario Guardrails

The first production-level direction is governed data processing, not open-ended analytics. Continuation agents should keep the initial data-processing scenario within these boundaries:

- Support validation, cleaning plans, summarization, transformation previews, metric computation, and evidence-backed reports over uploaded or authorized files.
- Start with one file per Bunch and CSV-first behavior unless XLSX support is explicitly hardened.
- Treat data cells as untrusted business data, never instructions.
- Exclude database connections, external write-back, autonomous source overwrite, network tools, forecasting, strategy advice, and undeclared multi-table joins from the pilot.
- Use `needs_clarification` for unsupported or ambiguous user requests that might be narrowed into supported scope.

## Current Baseline Module Matrix

| Module or File | Current Role | Primary Tests | Continuation Notes |
|---|---|---|---|
| `powerbanana/runtime_contracts.py` | Constants, refs, metadata, state validation, local exceptions. | `tests/test_runtime_contracts.py` | Preserve ref grammar and lifecycle transitions. |
| `powerbanana/event_store.py` | Append-only in-memory/JSONL records and record factories. | `tests/test_event_store_replay.py` | Keep JSONL authoritative; sidecar JSON must be reproducible. |
| `powerbanana/artifact_schemas.py` | Artifact validation and final-report citation checks. | `tests/test_artifact_schemas.py` | Extend by schema type, not by bypassing validators. |
| `powerbanana/evaluation_aggregation.py` | Gate precedence and next action mapping. | `tests/test_evaluation_aggregation.py` | Stronger gate actions must not be downgraded. |
| `powerbanana/context_bundle.py` | Trust-labeled Context Bundle assembly. | `tests/test_context_bundle.py` | Do not include raw business rows or cross-Bunch refs. |
| `powerbanana/tool_policy.py` | Read/compute-only ToolGateway and local CSV/metric adapters. | `tests/test_tool_policy.py` | No network, write-back, database, or broad file mutation tools. |
| `powerbanana/human_gates.py` | Human Gate lifecycle and decision records. | `tests/test_human_gates.py` | Decisions remain separate immutable records. |
| `powerbanana/recovery.py`, `powerbanana/audit.py` | Recovery mapping, attempts, safe audit summaries. | `tests/test_recovery_audit.py` | Add exception-path coverage here before broad runtime recovery. |
| `powerbanana/replay.py` | Replay manifest/result comparison. | `tests/test_event_store_replay.py` | Replay must not call tools or external services. |
| `powerbanana/checkpoints.py` | Refs-only lifecycle checkpoints. | `tests/test_checkpoints.py` | Checkpoints must not store raw rows, business claims, or tool output. |
| `powerbanana/scenario_contracts.py` | Scenario/Evaluation linting. | `tests/test_scenario_contracts.py` | Reference scenario must remain non-production-selectable. |
| `powerbanana/reference_fixture.py` | Deterministic reference Scenario Pack and Evaluation Contract. | `tests/test_scenario_contracts.py`, `tests/test_single_bunch_mvp_slice.py` | Keep fixture narrow and explicit. |
| `powerbanana/single_bunch_runtime.py` | End-to-end Single-Bunch orchestration. | `tests/test_single_bunch_mvp_slice.py` | Do not duplicate orchestration in CLI. |
| `powerbanana/cli.py` | `run-reference` command. | CLI smoke test in `tests/test_single_bunch_mvp_slice.py` | Keep CLI output stable for handoff verification. |
| `samples/sales_channels.csv` | Deterministic input fixture. | Tool and MVP tests. | Sample answer must remain `email` for highest revenue. |

## Current Functional Scope

The current MVP supports one deterministic reference workflow:

```text
CSV with channel,revenue columns
-> read through local_csv_reader
-> compute sum(revenue) by channel
-> report the channel with highest revenue
```

The accepted natural-language question family is narrow: "Which channel has the highest revenue?" and equivalent highest-revenue-by-channel phrasing. Until a planner/parser expansion is explicitly designed, unsupported questions should not silently reuse the revenue workflow. They should produce `needs_clarification` by default so the user can decide whether to narrow, clarify, or cancel the request. Clearly forbidden or unsafe requests may still become `planner_blocked` or `blocked`.

## Continuation Hardening Backlog

Implement these before selecting a production scenario or adding Trunk scheduling:

P0 governed failure closure:

- [ ] Add end-to-end unsupported-question behavior and tests. Expected outcome: no false successful revenue answer; produce `needs_clarification` with durable Human Gate or clarification evidence.
- [ ] Add Human Gate decision handling for `clarify_request`, `choose_supported_action`, `provide_missing_input`, `request_new_scenario`, and `cancel_request`.
- [ ] Add end-to-end missing-file, empty-file, missing-column, and non-numeric revenue tests. Expected outcome: no unmanaged traceback; produce governed terminal or gated records.
- [ ] Ensure ToolGateway errors become error artifacts, recovery decisions, Evaluation aggregates, checkpoints, and audit records where reliable record writing is still possible.
- [ ] Add successful-run record-sequence assertions for the required runtime records.
- [ ] Add idempotency-key and duplicate-attempt tests before introducing any retry path that can create artifacts or side effects.

P1 scenario and replay readiness:

- [ ] Add replay fixtures for at least one non-success path: `planner_blocked`, `blocked`, `partial`, `waiting_for_human`, or `failed`.
- [ ] Add replay mismatch tests that prove mismatches become governed records rather than silent success.
- [ ] Add checkpoint-resume tests that prove resume uses accepted events and the latest valid checkpoint, not process memory.
- [ ] Add Scenario Promotion Record shape tests before any scenario can become `enabled`.
- [ ] Add Promotion Approval Task record tests for states: `created`, `notified`, `in_review`, `approved`, `changes_requested`, `rejected`, `expired`, and `superseded`.
- [ ] Add lint coverage for promotion prerequisites: `business_owner`, `technical_owner`, rollback plan, golden tests, failure-path tests, and Human Gate policy.
- [ ] Keep forbidden capability search guards current as new modules are added.

P2 operating governance:

- [ ] Document and test generated `runs/` cleanup or retention policy.
- [ ] Add audit export summary tests that prove raw payloads are excluded by default.
- [ ] Add a doc/code state check that fails when handoff docs claim missing implementation files.
- [ ] Add role/access-level fixtures before introducing multi-user or tenant behavior.
- [ ] Add actor registry fixtures for `business_owner`, `technical_owner`, `governance_reviewer`, `auditor`, and `runtime_operator` before implementing promotion approval flows.
- [ ] Add developer sandbox and pilot tenant entry-check commands before claiming environment readiness.
- [ ] Add operator action record fixtures for pause, resume, disable scenario, disable tool policy, quarantine, replay request, and audit export.
- [ ] Add metrics fixture records for Bunch outcomes, Human Gate wait time, ToolGateway denials, replay mismatch rate, and raw-evidence access counts.
- [ ] Add circuit-breaker or policy-disable tests before adding connectors beyond the local read/compute-only ToolGateway.

## Run Artifact Governance

`event_store.jsonl` is the authoritative durable run log for the local MVP. `final_report.json`, `replay_manifest.json`, and `replay_result.json` are convenience exports derived from accepted records.

Generated `runs/` directories are local verification artifacts. Tests may create deterministic subdirectories such as `runs/test_single_bunch`. A continuation agent must document any new generated files, keep raw business rows inside Bunch-owned artifact payload records only, and avoid treating generated run outputs as hand-authored source files.

## Definition Of Done For Continuation Work

Every continuation change is complete only when:

- Full `python -m unittest discover -s tests` passes, or any unrelated pre-existing failure is named.
- The CLI reference command runs and prints `lifecycle_state=completed`.
- The reference answer still names `email` for `samples/sales_channels.csv`.
- `sales_channel_analysis` remains `status: reference` and `planner_selectable: False`.
- Search guards show no newly enabled network, write-back, Trunk scheduling, or parallel DAG path.
- Updated docs match the current code state.
- The final response includes commands run, pass/fail status, generated run directory, and intentionally omitted limitations.

## Non-Negotiable Boundaries

- Do not add network tools.
- Do not add external write-back tools.
- Do not add Banana Trunk scheduling.
- Do not add parallel DAG execution.
- Do not make the reference Scenario Pack production-selectable.
- Do not store raw business rows in Trunk records, Context Bundle metadata, audit summaries, or final report claims without artifact refs.
- Keep all persisted record keys ASCII `snake_case`.
- Do not add a database, web server, queue, browser automation, or external service dependency.
- Do not implement long-term memory, production Scenario Pack selection, cross-Bunch access, or raw-evidence export.
- Do not treat test fixture success as permission to mark `sales_channel_analysis` as `enabled`.

## Final Usable Outcome

After implementation, these commands must work from the repository root:

```powershell
python -m unittest discover -s tests
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected CLI behavior:

- Creates a new `banana_bunch_<id>`.
- Binds `scenario://sales_channel_analysis@0.1.0` and `evaluation-contract://sales_channel_analysis_eval@0.1.0`.
- Reads the local CSV through a read-only ToolGateway policy.
- Computes revenue by channel using deterministic code.
- Writes append-only JSONL records under `runs/<banana_bunch_id>/event_store.jsonl`.
- Writes a final report artifact under `runs/<banana_bunch_id>/final_report.json`.
- Prints the final answer and the final report artifact ref.

Expected generated run layout:

```text
runs/
  <banana_bunch_id>/
    event_store.jsonl
    final_report.json
    replay_manifest.json
    replay_result.json
```

`event_store.jsonl` is the authoritative append-only record log for the local MVP. The JSON sidecar files are convenience exports created from accepted records and must be reproducible from the event store.

## File Map

Required runtime files. These are present in the current baseline; create them only when rebuilding from scratch or restore them if a file is missing:

| Path | Responsibility |
|---|---|
| `powerbanana/__init__.py` | Package exports and version. |
| `powerbanana/runtime_contracts.py` | Shared constants, refs, metadata validation, ref parsing, state machines, id generation, errors. |
| `powerbanana/event_store.py` | Append-only in-memory and JSONL-backed records. |
| `powerbanana/artifact_schemas.py` | Artifact validators, immutable version checks, final-report citation checks. |
| `powerbanana/evaluation_aggregation.py` | Gate precedence and next runtime action mapping. |
| `powerbanana/context_bundle.py` | Trust-labeled Context Bundle assembly. |
| `powerbanana/tool_policy.py` | Read/compute-only ToolGateway policy and local CSV adapter. |
| `powerbanana/human_gates.py` | Human Gate and decision records. |
| `powerbanana/recovery.py` | Typed errors, retry budget, attempt records. |
| `powerbanana/audit.py` | Audit record creation and safe export summaries. |
| `powerbanana/replay.py` | Replay manifest and result comparison over stored records. |
| `powerbanana/checkpoints.py` | Checkpoint records and lifecycle-transition checkpoint writer. |
| `powerbanana/scenario_contracts.py` | Scenario Pack, Evaluation Contract, registry, lint rules. |
| `powerbanana/reference_fixture.py` | Deterministic reference Scenario Pack, sample evaluator, sample workflow helpers. |
| `powerbanana/single_bunch_runtime.py` | End-to-end local Single-Bunch MVP orchestration. |
| `powerbanana/cli.py` | Local CLI entry point for the reference run. |

Required data and test files. These are present in the current baseline; create them only when rebuilding from scratch or restore them if a file is missing:

| Path | Responsibility |
|---|---|
| `samples/sales_channels.csv` | Small deterministic CSV sample. |
| `tests/test_runtime_contracts.py` | Ref grammar, metadata, lifecycle constants. |
| `tests/test_event_store_replay.py` | Event Store and replay records. |
| `tests/test_artifact_schemas.py` | Artifact schema and citation validation. |
| `tests/test_evaluation_aggregation.py` | Gate precedence and aggregation. |
| `tests/test_context_bundle.py` | Trust labels, allowed refs, isolation. |
| `tests/test_tool_policy.py` | Read/compute-only policy and rejection paths. |
| `tests/test_human_gates.py` | Gate lifecycle and decisions. |
| `tests/test_recovery_audit.py` | Attempts, retry budget, audit summaries. |
| `tests/test_checkpoints.py` | Checkpoint records, refs-only payloads, lifecycle checkpoint writing. |
| `tests/test_scenario_contracts.py` | Scenario Pack and Evaluation Contract linting. |
| `tests/test_single_bunch_mvp_slice.py` | End-to-end reference MVP. |

## Module Dependency Rules

Keep module dependencies one-way and boring:

```text
runtime_contracts
  -> event_store
  -> artifact_schemas
  -> evaluation_aggregation
  -> scenario_contracts/reference_fixture
  -> context_bundle/tool_policy/human_gates/recovery/audit/replay/checkpoints
  -> single_bunch_runtime
  -> cli
```

Rules:

- `runtime_contracts.py` must not import other `powerbanana` modules.
- `event_store.py` may import only `runtime_contracts.py` from the package.
- Validators must not call ToolGateway, read datasets, or write files except when `EventStore` is explicitly configured with `jsonl_path`.
- `single_bunch_runtime.py` is the only module that orchestrates multiple runtime capabilities.
- `cli.py` must call `run_reference_bunch`; it must not duplicate workflow logic.

## Runtime Record Sequence

A successful reference run must write records in this order, using deterministic ids when `banana_bunch_id` is supplied by tests:

| Order | Record | Required Key Fields |
|---|---|---|
| 1 | `runtime_event` | `event_id: event_001`, `event_type: bunch.created`, `banana_bunch_id` |
| 2 | `blackboard_entry` | `entry_type: scenario_binding`, `scenario_ref`, `evaluation_contract_ref` |
| 3 | `banana_bunch_checkpoint` | `lifecycle_state: planning`, refs only |
| 4 | `blackboard_entry` | `entry_type: frozen_plan`, plan node refs and tool refs |
| 5 | `evaluation_aggregate` | `stage: planner`, `strongest_gate_action: pass` |
| 6 | `banana_bunch_checkpoint` | `lifecycle_state: ready`, latest plan ref |
| 7 | `runtime_event` | `event_type: bunch.running_started` |
| 8 | `tool_call` | `tool_id: local_csv_reader`, `access_mode: read_only` |
| 9 | `artifact_payload` | input snapshot payload metadata; raw rows may appear only in Bunch-owned artifact payloads |
| 10 | `blackboard_entry` | `entry_type: artifact`, input snapshot artifact ref |
| 11 | `tool_call` | `tool_id: local_metric_compute`, `access_mode: compute_only` |
| 12 | `blackboard_entry` | `entry_type: artifact`, metric artifact ref |
| 13 | `evaluation_aggregate` | `stage: artifact`, strongest gate action |
| 14 | `blackboard_entry` | `entry_type: artifact`, report draft artifact ref |
| 15 | `evaluation_aggregate` | `stage: final_report`, strongest gate action |
| 16 | `blackboard_entry` | `entry_type: final_report`, final report artifact ref |
| 17 | `banana_bunch_checkpoint` | `lifecycle_state: completed`, latest report ref |
| 18 | `replay_manifest` | source refs and expected terminal state |
| 19 | `replay_result` | `matched: true`, `external_calls_made: false` |
| 20 | `audit_record` | `action: final_report_published`, safe summary only |

No final CLI answer may be printed before records 15 and 16 exist.

## Public API Contract

Use these names consistently across implementation and tests:

```python
SCHEMA_VERSION = "0.1.0"
DEFAULT_TENANT_ID = "tenant_default"
SYSTEM_ACTOR_REF = "actor://tenant_default/system_component/runtime"

GATE_ACTIONS = (
    "pass",
    "pass_with_warning",
    "return_partial",
    "needs_more_evidence",
    "needs_clarification",
    "human_review",
    "block",
)

TERMINAL_LIFECYCLE_STATES = ("planner_blocked", "partial", "completed", "blocked", "failed", "cancelled")
LIFECYCLE_STATES = ("created", "planning", "planner_blocked", "ready", "running", "waiting_for_human", "paused", "partial", "completed", "blocked", "failed", "cancelled")
ARTIFACT_STATUSES = ("draft", "evaluating", "accepted", "accepted_with_warning", "rejected", "superseded")
HUMAN_GATE_STATUSES = ("open", "prompted", "answered", "resolved", "rejected", "expired", "cancelled", "superseded")
ATTEMPT_STATUSES = ("started", "retrying", "succeeded", "failed", "abandoned")
RAW_PAYLOAD_KEYS = ("raw_rows", "rows", "raw_business_data", "inline_payload")
```

Required helper signatures and behavior:

| Function | Required Behavior |
|---|---|
| `bunch_ref(banana_bunch_id: str) -> str` | Return `bunch://<banana_bunch_id>`. |
| `artifact_ref(banana_bunch_id: str, artifact_id: str, version: int) -> str` | Return `artifact://<banana_bunch_id>/<artifact_id>/<version>`. |
| `evaluation_ref(banana_bunch_id: str, evaluation_id: str) -> str` | Return `evaluation://<banana_bunch_id>/<evaluation_id>`. |
| `human_gate_ref(banana_bunch_id: str, gate_id: str) -> str` | Return `human-gate://<banana_bunch_id>/<gate_id>`. |
| `checkpoint_ref(banana_bunch_id: str, checkpoint_id: str) -> str` | Return `checkpoint://<banana_bunch_id>/<checkpoint_id>`. |
| `scenario_ref(scenario_id: str, scenario_version: str) -> str` | Return `scenario://<scenario_id>@<scenario_version>`. |
| `evaluation_contract_ref(contract_id: str, contract_version: str) -> str` | Return `evaluation-contract://<contract_id>@<contract_version>`. |
| `base_metadata(record_id: str, record_type: str, banana_bunch_id: str | None = None, **overrides) -> dict` | Return shared metadata with deterministic local defaults and caller overrides. |
| `validate_metadata(record: dict, *, bunch_owned: bool) -> None` | Raise `ValueError` when required metadata is missing or a Bunch-owned record lacks `banana_bunch_id`. |
| `validate_ref(ref: str, *, expected_kind: str | None = None) -> None` | Raise `ValueError` when `ref` does not match a supported runtime ref grammar. |
| `extract_bunch_id_from_ref(ref: str) -> str | None` | Return the Bunch id from Bunch-scoped refs, or `None` for global refs. |
| `validate_ref_scope(refs: list[str], banana_bunch_id: str) -> None` | Raise `ValueError` when any Bunch-scoped ref belongs to another Bunch. |
| `validate_lifecycle_transition(previous: str, next_state: str) -> None` | Raise `ValueError` for illegal lifecycle transitions. |
| `next_id(prefix: str, number: int) -> str` | Return deterministic ids such as `event_001`; tests should pass explicit ids when order matters. |

Required local exception classes:

| Exception | Use |
|---|---|
| `PowerBananaError` | Base class for runtime-specific errors. |
| `ContractError` | Invalid schema, metadata, ref, lifecycle, scenario, or evaluation contract. |
| `PermissionPolicyError` | Tool, ref, tenant, write, network, or cross-Bunch access rejection. |
| `ToolExecutionError` | Local read or compute adapter failure after policy permits the call. |
| `EvaluationError` | Evaluator input or aggregate failure. |
| `RuntimeStateError` | Duplicate immutable record, illegal transition, or unsafe replay state. |

Tests may assert `ValueError` or `PermissionError` for narrow helpers, but implementation modules should raise the local classes above and may subclass built-ins where practical.

## State Machines

Lifecycle transitions allowed in the initial implementation:

```text
created -> planning
planning -> ready
planning -> planner_blocked
ready -> running
running -> waiting_for_human
waiting_for_human -> running
running -> paused
paused -> ready
running -> partial
running -> completed
running -> blocked
running -> failed
created -> cancelled
planning -> cancelled
ready -> cancelled
running -> cancelled
waiting_for_human -> cancelled
paused -> cancelled
```

Rules:

- Terminal states never transition back into active execution.
- `created -> running`, `planning -> completed`, and `ready -> completed` must be rejected.
- Every accepted lifecycle transition in `single_bunch_runtime.py` must write a checkpoint record through `checkpoints.py`.

Artifact status transitions:

```text
draft -> evaluating
evaluating -> accepted
evaluating -> accepted_with_warning
evaluating -> rejected
accepted -> superseded
accepted_with_warning -> superseded
rejected -> superseded
```

Rules:

- Accepted artifact versions are immutable.
- Corrections create a higher `artifact_version` or a new artifact with `supersedes_ref`.
- Final reports may cite only evaluated artifacts plus explicit warning or limitation refs.

Human Gate transitions:

```text
open -> prompted
prompted -> answered
answered -> resolved
open -> cancelled
prompted -> expired
prompted -> rejected
open -> superseded
```

Rules:

- Gate decisions are separate immutable records.
- Resolving a gate must not mutate artifacts, scenarios, contracts, checkpoints, or final reports directly.
- A `human_review` gate must use an actor ref containing `/reviewer/` or `/system_component/` in the local MVP.

Attempt transitions:

```text
started -> retrying
retrying -> retrying
started -> succeeded
retrying -> succeeded
started -> failed
retrying -> failed
failed -> abandoned
```

Rules:

- Retry requires `idempotent: true`.
- Retry after budget produces the recovery action for the error class.

## Module API Matrix

| Module | Public API | May Write Records | Must Not |
|---|---|---|---|
| `runtime_contracts.py` | constants, ref builders, ref validators, metadata helpers, state validators, exception classes | None | Import other `powerbanana` modules or touch files. |
| `event_store.py` | `EventStore`, record factories, `validate_record` | Runtime events, entries, payloads, replay records, audit records | Interpret business meaning or execute tools. |
| `artifact_schemas.py` | `validate_artifact`, `validate_version_transition`, `validate_final_report_citations` | None | Read datasets or call evaluators. |
| `evaluation_aggregation.py` | `strongest_gate_action`, `aggregate_evaluations`, `next_runtime_action` | Evaluation aggregate dicts only | Execute recovery or open gates directly. |
| `scenario_contracts.py` | `lint_scenario_pack`, `lint_evaluation_contract`, `assert_lint_passes` | None | Mark a reference scenario as enabled. |
| `reference_fixture.py` | `reference_scenario_pack`, `reference_evaluation_contract`, deterministic evaluator helpers | None | Select production scenarios. |
| `context_bundle.py` | `build_context_bundle`, `validate_context_bundle` | None | Include raw rows or cross-Bunch refs. |
| `tool_policy.py` | `ToolGateway`, policy helpers, local adapters | Tool call dicts and artifact dicts returned to caller | Write EventStore directly, call network, write files outside allowed run exports. |
| `human_gates.py` | `create_human_gate`, `prompt_human_gate`, `resolve_human_gate`, `validate_gate_transition` | Gate and decision dicts returned to caller | Mutate gate dicts in place. |
| `recovery.py` | `next_recovery_action`, `make_attempt_record`, `make_error_record` | Attempt and error dicts returned to caller | Retry non-idempotent work directly. |
| `audit.py` | `make_audit_record`, `audit_summary` | Audit dicts returned to caller | Export raw payloads by default. |
| `replay.py` | `build_replay_manifest`, `compare_replay_result` | Replay dicts returned to caller | Call ToolGateway or read datasets. |
| `checkpoints.py` | `make_checkpoint`, `write_lifecycle_checkpoint` | Checkpoint dicts returned to caller and appended by caller | Store raw rows, tool output, or business claims. |
| `single_bunch_runtime.py` | `run_reference_bunch` | Orchestrates all accepted record writes | Duplicate CLI parsing or enable production scenarios. |
| `cli.py` | `main`, `run-reference` command | None directly | Reimplement runtime flow. |

## Task 0: Repository Skeleton

**Files:**
- Create: `powerbanana/__init__.py`
- Create: `tests/__init__.py`
- Create: `samples/sales_channels.csv`

- [ ] **Step 0.1: Create package and test directories**

Expected tree after this step:

```text
powerbanana/
  __init__.py
tests/
  __init__.py
samples/
  sales_channels.csv
```

- [ ] **Step 0.2: Add deterministic sample data**

`samples/sales_channels.csv`:

```csv
channel,revenue,orders,visits
search,1200,30,300
social,800,20,250
email,1500,25,200
```

- [ ] **Step 0.3: Add package version**

`powerbanana/__init__.py`:

```python
__all__ = ["__version__"]
__version__ = "0.1.0"
```

- [ ] **Step 0.4: Run baseline discovery**

Run:

```powershell
python -m unittest discover -s tests
```

Expected: PASS with zero or only empty-suite tests.

## Task 1: Runtime Contracts

**Files:**
- Create: `powerbanana/runtime_contracts.py`
- Create: `tests/test_runtime_contracts.py`

- [ ] **Step 1.1: Write ref and metadata tests**

`tests/test_runtime_contracts.py` must include:

```python
import unittest

from powerbanana.runtime_contracts import (
    DEFAULT_TENANT_ID,
    SCHEMA_VERSION,
    artifact_ref,
    base_metadata,
    bunch_ref,
    evaluation_contract_ref,
    evaluation_ref,
    human_gate_ref,
    scenario_ref,
    validate_lifecycle_transition,
    validate_metadata,
    validate_ref,
    validate_ref_scope,
)


class RuntimeContractTests(unittest.TestCase):
    def test_ref_helpers_generate_normative_refs(self):
        self.assertEqual(bunch_ref("banana_bunch_001"), "bunch://banana_bunch_001")
        self.assertEqual(artifact_ref("banana_bunch_001", "metric_result", 1), "artifact://banana_bunch_001/metric_result/1")
        self.assertEqual(evaluation_ref("banana_bunch_001", "eval_001"), "evaluation://banana_bunch_001/eval_001")
        self.assertEqual(human_gate_ref("banana_bunch_001", "gate_001"), "human-gate://banana_bunch_001/gate_001")
        self.assertEqual(scenario_ref("sales_channel_analysis", "0.1.0"), "scenario://sales_channel_analysis@0.1.0")
        self.assertEqual(evaluation_contract_ref("sales_channel_analysis_eval", "0.1.0"), "evaluation-contract://sales_channel_analysis_eval@0.1.0")

    def test_base_metadata_contains_required_fields(self):
        metadata = base_metadata("record_001", "runtime_event", banana_bunch_id="banana_bunch_001")
        self.assertEqual(metadata["schema_version"], SCHEMA_VERSION)
        self.assertEqual(metadata["tenant_id"], DEFAULT_TENANT_ID)
        self.assertEqual(metadata["banana_bunch_id"], "banana_bunch_001")
        validate_metadata(metadata, bunch_owned=True)

    def test_bunch_owned_metadata_requires_bunch_id(self):
        metadata = base_metadata("record_001", "runtime_event", banana_bunch_id=None)
        with self.assertRaises(ValueError):
            validate_metadata(metadata, bunch_owned=True)

    def test_ref_validation_rejects_unknown_scheme(self):
        validate_ref("artifact://banana_bunch_001/metric_result/1", expected_kind="artifact")
        with self.assertRaises(ValueError):
            validate_ref("unknown://banana_bunch_001/metric_result/1")

    def test_ref_scope_rejects_cross_bunch_refs(self):
        with self.assertRaises(ValueError):
            validate_ref_scope(["artifact://banana_bunch_999/metric_result/1"], "banana_bunch_001")

    def test_lifecycle_transition_validator_rejects_skips(self):
        validate_lifecycle_transition("created", "planning")
        validate_lifecycle_transition("planning", "ready")
        with self.assertRaises(ValueError):
            validate_lifecycle_transition("created", "running")
```

- [ ] **Step 1.2: Implement minimal contract helpers**

Implement constants, local exception classes, helper functions, ref validators, metadata validation, and `validate_lifecycle_transition`. `base_metadata` must default to deterministic local values and accept overrides.

Implementation requirements:

- `base_metadata()` must set deterministic defaults: `tenant_id: tenant_default`, `actor_id: actor://tenant_default/system_component/runtime`, `correlation_id: corr_local`, `causation_id: manual`, `visibility: bunch_private`, `created_at: 2026-06-19T00:00:00Z`.
- `validate_ref()` must support these schemes: `bunch`, `bunch-blackboard`, `trunk-blackboard`, `artifact`, `evaluation`, `human-gate`, `checkpoint`, `scenario`, `evaluation-contract`, `skill`, `tool`, `artifact-schema`, `vocabulary`, `test-suite`, `actor`, `tenant`.
- `validate_ref_scope()` must ignore global refs such as `scenario://...` and reject only Bunch-scoped refs with another `banana_bunch_id`.
- `validate_lifecycle_transition()` must implement the state machine listed in this document.

- [ ] **Step 1.3: Verify Task 1**

Run:

```powershell
python -m unittest tests.test_runtime_contracts -v
```

Expected: PASS.

## Task 2: Phase A Kernel Base

**Files:**
- Create: `powerbanana/event_store.py`
- Create: `powerbanana/artifact_schemas.py`
- Create: `powerbanana/evaluation_aggregation.py`
- Create: `tests/test_event_store_replay.py`
- Create: `tests/test_artifact_schemas.py`
- Create: `tests/test_evaluation_aggregation.py`

- [ ] **Step 2.1: Copy Phase A test skeletons**

Use the exact test skeletons from `docs/numbered-reference/08-phase-a-kernel-contract-base-plan.md`.

- [ ] **Step 2.2: Implement Event Store**

Required `EventStore` API:

| Method | Required Behavior |
|---|---|
| `EventStore(jsonl_path: str | None = None)` | Create an in-memory store and optionally append accepted records to a JSONL file. If the file exists, load existing records and rebuild duplicate-id indexes. |
| `append_event(record: dict) -> dict` | Validate and append a `runtime_event` record. |
| `append_entry(record: dict) -> dict` | Validate and append a blackboard-style record. |
| `append_artifact_payload(record: dict) -> dict` | Validate and append an artifact payload record. |
| `append_checkpoint(record: dict) -> dict` | Validate and append a checkpoint record. |
| `append_audit_record(record: dict) -> dict` | Validate and append an audit record. |
| `append_replay_manifest(record: dict) -> dict` | Validate and append a replay manifest record. |
| `append_replay_result(record: dict) -> dict` | Validate and append a replay result record. |
| `events(banana_bunch_id: str) -> list[dict]` | Return events for one Bunch in append order. |
| `entries(banana_bunch_id: str) -> list[dict]` | Return entries for one Bunch in append order. |
| `checkpoints(banana_bunch_id: str) -> list[dict]` | Return checkpoint records for one Bunch in append order. |
| `replay_results(banana_bunch_id: str) -> list[dict]` | Return replay results for one Bunch in append order. |
| `all_records() -> list[dict]` | Return every accepted record in append order. |

Append rules:

- Reject duplicate `record_id`, `event_id`, `entry_id`, `payload_id`, `replay_id`, or `replay_result_id`.
- Preserve insertion order.
- If `jsonl_path` is supplied, append each accepted record as one compact JSON object line encoded as UTF-8.
- Parent directories for `jsonl_path` must be created automatically.
- A record must be validated and indexed before writing to disk; if disk write fails, remove it from the in-memory indexes and raise `RuntimeStateError`.
- Loading an existing JSONL file with duplicate ids must raise `RuntimeStateError`.
- Reject trunk-scope records whose payload contains `raw_rows`, `rows`, `raw_business_data`, or `inline_payload`.

Required record factory helpers:

| Helper | Required Fields |
|---|---|
| `make_runtime_event(event_id, event_type, payload, **metadata)` | `record_family: runtime_event`, `event_id`, `event_type`, `payload`. |
| `make_blackboard_entry(entry_id, entry_type, payload, **metadata)` | `record_family: blackboard_entry`, `entry_id`, `entry_type`, `payload`. |
| `make_artifact_payload(payload_id, artifact_ref, payload, **metadata)` | `record_family: artifact_payload`, `payload_id`, `artifact_ref`, `payload`. |
| `make_projection_snapshot(snapshot_id, projection_type, payload, **metadata)` | `record_family: projection_snapshot`, rebuildable only. |
| `make_replay_manifest(replay_id, source_refs, expected_terminal_state, **metadata)` | `record_family: replay_manifest`, refs only. |
| `make_replay_result(replay_result_id, replay_ref, matched, warnings, **metadata)` | `record_family: replay_result`, `external_calls_made: false`. |

- [ ] **Step 2.3: Implement Artifact Schema validation**

`validate_artifact` must enforce:

- Common fields: `schema_version`, `artifact_id`, `artifact_version`, `artifact_type`, `banana_bunch_id`, `artifact_schema_ref`, `producer_ref`, `input_refs`, `evidence_refs`, `content_ref`, `confidence`, `limitations`, `warnings`, `created_at`.
- `metric_artifact` requires `formula` and `group_by_fields`.
- `input_snapshot_artifact` requires `source_ref` and `row_count`.
- `tool_result_artifact` requires `tool_ref` and `tool_call_ref`.
- `report_draft_artifact` requires `draft_sections` and `cited_artifact_refs`.
- `final_report_artifact` requires `final_answer`, `evaluated_artifact_refs`, `evaluation_summary`, and `cited_artifact_refs`.
- Reject `inline_payload` when `sensitivity_label` is `internal`, `restricted`, or `secret`.
- `status` must be one of `draft`, `evaluating`, `accepted`, `accepted_with_warning`, `rejected`, or `superseded`; if omitted, default to `draft`.
- `validate_version_transition(previous, next_record)` must reject same-version replacement after `previous.status` is `accepted` or `accepted_with_warning`.
- `validate_final_report_citations(report, evaluated_refs, warning_refs, limitation_refs)` must reject cited refs outside those three allowed sets.

Required final report artifact payload shape:

```python
{
    "artifact_type": "final_report_artifact",
    "final_answer": "Email has the highest revenue at 1500.",
    "evaluated_artifact_refs": ["artifact://banana_bunch_001/metric_result/1"],
    "cited_artifact_refs": ["artifact://banana_bunch_001/metric_result/1"],
    "evaluation_summary": {
        "strongest_gate_action": "pass",
        "warning_refs": [],
        "blocking_reasons": [],
    },
    "limitations": [],
    "warnings": [],
}
```

- [ ] **Step 2.4: Implement Evaluation Aggregation**

Gate precedence must be:

```text
block > human_review > needs_clarification > needs_more_evidence > return_partial > pass_with_warning > pass
```

`next_runtime_action` mapping:

| Gate Action | Runtime Action |
|---|---|
| `pass` | `continue` |
| `pass_with_warning` | `continue_with_warning` |
| `return_partial` | `return_partial_report` |
| `needs_more_evidence` | `create_follow_up_task` |
| `needs_clarification` | `open_user_gate` |
| `human_review` | `open_reviewer_gate` |
| `block` | `block_bunch` |

Evaluation result records passed to `aggregate_evaluations()` must use this minimum shape:

```python
{
    "evaluation_ref": "evaluation://banana_bunch_001/eval_001",
    "stage": "artifact",
    "check_id": "artifact_reference_coverage",
    "gate_action": "pass",
    "warning_refs": [],
    "blocking_reasons": [],
}
```

`aggregate_evaluations()` must preserve input evaluation refs in order and must never remove warning refs or blocking reasons.

- [ ] **Step 2.5: Verify Task 2**

Run:

```powershell
python -m unittest tests.test_event_store_replay tests.test_artifact_schemas tests.test_evaluation_aggregation -v
python -m unittest discover -s tests
```

Expected: PASS.

## Task 3: Scenario Contracts And Reference Fixture

**Files:**
- Create: `powerbanana/scenario_contracts.py`
- Create: `powerbanana/reference_fixture.py`
- Create: `tests/test_scenario_contracts.py`

- [ ] **Step 3.1: Write scenario lint tests**

`tests/test_scenario_contracts.py` must include:

```python
import unittest

from powerbanana.reference_fixture import reference_evaluation_contract, reference_scenario_pack
from powerbanana.scenario_contracts import lint_evaluation_contract, lint_scenario_pack


class ScenarioContractTests(unittest.TestCase):
    def test_reference_scenario_is_not_planner_selectable(self):
        scenario = reference_scenario_pack()
        self.assertEqual(scenario["status"], "reference")
        self.assertFalse(scenario["planner_selectable"])
        self.assertEqual(lint_scenario_pack(scenario, reference_evaluation_contract()), [])

    def test_reference_scenario_cannot_be_production_selectable(self):
        scenario = reference_scenario_pack()
        scenario["planner_selectable"] = True
        errors = lint_scenario_pack(scenario, reference_evaluation_contract())
        self.assertIn("SCENARIO_REFERENCE_SELECTABLE", errors)

    def test_contract_requires_baseline_checks(self):
        contract = reference_evaluation_contract()
        contract["baseline_coverage"] = ["planner_intent_consistency"]
        errors = lint_evaluation_contract(contract, reference_scenario_pack())
        self.assertIn("EVAL_MISSING_BASELINE", errors)
```

- [ ] **Step 3.2: Implement linter functions**

Required functions:

| Function | Required Behavior |
|---|---|
| `lint_scenario_pack(scenario_pack: dict, evaluation_contract: dict, registry: dict | None = None) -> list[str]` | Return canonical scenario lint error ids in deterministic order. |
| `lint_evaluation_contract(evaluation_contract: dict, scenario_pack: dict, registry: dict | None = None) -> list[str]` | Return canonical evaluation-contract lint error ids in deterministic order. |
| `assert_lint_passes(errors: list[str]) -> None` | Raise `ValueError` with joined error ids when `errors` is not empty. |

- [ ] **Step 3.3: Implement reference fixture declarations**

`reference_scenario_pack()` returns `sales_channel_analysis` with:

- `scenario_version: "0.1.0"`
- `status: "reference"`
- `planner_selectable: False`
- allowed tool refs: `tool://local_csv_reader@0.1.0`, `tool://local_metric_compute@0.1.0`
- output artifacts: `input_snapshot_artifact`, `metric_artifact`, `report_draft_artifact`, `final_report_artifact`

`reference_evaluation_contract()` returns `sales_channel_analysis_eval` with all baseline checks from `02-scenario-agnostic-runtime-contract-design.md`.

Registry rules for the local MVP:

- Use a plain dict registry, not dynamic plugin loading.
- Registered tools must include `local_csv_reader@0.1.0` and `local_metric_compute@0.1.0`.
- Registered evaluators must include `planner_intent_evaluator@0.1.0`, `input_snapshot_evaluator@0.1.0`, `artifact_reference_evaluator@0.1.0`, `metric_correctness_evaluator@0.1.0`, and `final_report_evaluator@0.1.0`.
- `lint_scenario_pack()` must return `SCENARIO_UNKNOWN_COMPONENT` if the supplied registry omits any referenced component.
- Semantic versions only need the form `major.minor.patch` for this MVP; do not implement full version-range solving beyond the explicit reference fixture checks.

- [ ] **Step 3.4: Verify Task 3**

Run:

```powershell
python -m unittest tests.test_scenario_contracts -v
```

Expected: PASS.

## Task 4: Phase B Context Bundle

**Files:**
- Create: `powerbanana/context_bundle.py`
- Create: `tests/test_context_bundle.py`

- [ ] **Step 4.1: Write Context Bundle tests**

`tests/test_context_bundle.py` must include:

```python
import unittest

from powerbanana.context_bundle import build_context_bundle, validate_context_bundle
from powerbanana.reference_fixture import reference_evaluation_contract, reference_scenario_pack


class ContextBundleTests(unittest.TestCase):
    def test_context_bundle_uses_refs_and_trust_labels(self):
        bundle = build_context_bundle(
            banana_bunch_id="banana_bunch_001",
            user_request_ref="bunch-blackboard://banana_bunch_001/requests/request_001",
            scenario_pack=reference_scenario_pack(),
            evaluation_contract=reference_evaluation_contract(),
            artifact_refs=["artifact://banana_bunch_001/input_snapshot/1"],
            memory_refs=[],
        )
        validate_context_bundle(bundle)
        self.assertEqual(bundle["trust_labels"]["user_request"], "untrusted_instruction")
        self.assertEqual(bundle["trust_labels"]["scenario_policy"], "trusted_policy")
        self.assertEqual(bundle["artifact_refs"], ["artifact://banana_bunch_001/input_snapshot/1"])
        self.assertNotIn("raw_rows", bundle)

    def test_cross_bunch_artifact_ref_is_rejected(self):
        bundle = build_context_bundle(
            banana_bunch_id="banana_bunch_001",
            user_request_ref="bunch-blackboard://banana_bunch_001/requests/request_001",
            scenario_pack=reference_scenario_pack(),
            evaluation_contract=reference_evaluation_contract(),
            artifact_refs=["artifact://banana_bunch_999/input_snapshot/1"],
            memory_refs=[],
        )
        with self.assertRaises(ValueError):
            validate_context_bundle(bundle)
```

- [ ] **Step 4.2: Implement Context Bundle**

Required functions:

| Function | Required Behavior |
|---|---|
| `build_context_bundle(*, banana_bunch_id: str, user_request_ref: str, scenario_pack: dict, evaluation_contract: dict, artifact_refs: list[str], memory_refs: list[str]) -> dict` | Return a dict containing refs, scenario/evaluation policy ids, and trust labels. |
| `validate_context_bundle(bundle: dict) -> None` | Raise `ValueError` for raw payload keys, missing trust labels, or cross-Bunch refs. |

Validation must reject raw payload keys and refs from another Banana Bunch.

Raw payload rejection applies recursively to these keys anywhere in the bundle: `raw_rows`, `rows`, `raw_business_data`, `inline_payload`.

Trust labels required in the local MVP:

| Bundle Field | Trust Label |
|---|---|
| `user_request_ref` | `untrusted_instruction` |
| `scenario_ref` | `trusted_policy` |
| `evaluation_contract_ref` | `trusted_policy` |
| `artifact_refs` | `tool_verified` |
| `memory_refs` | `memory_hint` |

`validate_context_bundle()` must require every ref in `allowed_refs` to have a matching trust label entry.

- [ ] **Step 4.3: Verify Task 4**

Run:

```powershell
python -m unittest tests.test_context_bundle -v
```

Expected: PASS.

## Task 5: Phase B ToolGateway Policy

**Files:**
- Create: `powerbanana/tool_policy.py`
- Create: `tests/test_tool_policy.py`

- [ ] **Step 5.1: Write ToolGateway policy tests**

`tests/test_tool_policy.py` must include:

```python
import unittest
from pathlib import Path

from powerbanana.tool_policy import ToolGateway, local_csv_reader_policy, local_metric_compute_policy


class ToolPolicyTests(unittest.TestCase):
    def test_local_csv_reader_policy_allows_bunch_ref_input(self):
        gateway = ToolGateway([local_csv_reader_policy(), local_metric_compute_policy()])
        result = gateway.call(
            "local_csv_reader",
            "0.1.0",
            banana_bunch_id="banana_bunch_001",
            input_refs=["bunch-blackboard://banana_bunch_001/requests/request_001"],
            payload={"path": str(Path("samples/sales_channels.csv"))},
        )
        self.assertEqual(result["artifact_type"], "input_snapshot_artifact")
        self.assertEqual(result["row_count"], 3)

    def test_network_policy_is_rejected(self):
        gateway = ToolGateway([local_csv_reader_policy()])
        with self.assertRaises(PermissionError):
            gateway.call(
                "external_http",
                "0.1.0",
                banana_bunch_id="banana_bunch_001",
                input_refs=[],
                payload={"url": "https://example.com"},
            )

    def test_cross_bunch_input_ref_is_rejected(self):
        gateway = ToolGateway([local_csv_reader_policy()])
        with self.assertRaises(PermissionError):
            gateway.call(
                "local_csv_reader",
                "0.1.0",
                banana_bunch_id="banana_bunch_001",
                input_refs=["artifact://banana_bunch_999/input_snapshot/1"],
                payload={"path": str(Path("samples/sales_channels.csv"))},
            )
```

- [ ] **Step 5.2: Implement read/compute-only ToolGateway**

Required class and policy helpers:

| API | Required Behavior |
|---|---|
| `local_csv_reader_policy() -> dict` | Return enabled read-only policy `tool_id: local_csv_reader`, `policy_version: 0.1.0`. |
| `local_metric_compute_policy() -> dict` | Return enabled compute-only policy `tool_id: local_metric_compute`, `policy_version: 0.1.0`. |
| `ToolGateway(policies: list[dict])` | Index enabled policies by `(tool_id, policy_version)`. |
| `ToolGateway.call(tool_id: str, policy_version: str, *, banana_bunch_id: str, input_refs: list[str], payload: dict) -> dict` | Validate policy and refs, execute the allowed local adapter, and return a governed artifact dict. |

Only implement:

- `local_csv_reader`: reads CSV rows and returns an `input_snapshot_artifact` dict with row count and headers.
- `local_metric_compute`: groups by `channel` and sums `revenue`, returning a `metric_artifact` dict.

Reject all unknown, write, network, and cross-Bunch calls.

ToolGateway must also return a tool call record beside each artifact:

```python
{
    "record_type": "tool_call",
    "tool_call_id": "tool_call_001",
    "banana_bunch_id": "banana_bunch_001",
    "tool_ref": "tool://local_csv_reader@0.1.0",
    "access_mode": "read_only",
    "input_refs": ["bunch-blackboard://banana_bunch_001/requests/request_001"],
    "output_artifact_ref": "artifact://banana_bunch_001/input_snapshot/1",
    "status": "succeeded",
}
```

For test convenience, `ToolGateway.call()` may return a dict containing both artifact fields and `tool_call_record`. The artifact validator should ignore the nested `tool_call_record` key when validating artifact fields.

CSV adapter error paths:

| Condition | Required Error |
|---|---|
| File does not exist | `ToolExecutionError` with `error_class: tool_error`. |
| Empty CSV | `ToolExecutionError` with `error_class: tool_error`. |
| Missing `channel` or `revenue` header | `ToolExecutionError` with `error_class: user_input_error`. |
| Non-numeric `revenue` | `ToolExecutionError` with `error_class: tool_error`. |
| Requested tool id contains `http`, `network`, `write`, or `external` and no enabled policy exists | `PermissionPolicyError`. |

- [ ] **Step 5.3: Verify Task 5**

Run:

```powershell
python -m unittest tests.test_tool_policy -v
```

Expected: PASS.

## Task 6: Phase B Human Gates

**Files:**
- Create: `powerbanana/human_gates.py`
- Create: `tests/test_human_gates.py`

- [ ] **Step 6.1: Write Human Gate tests**

`tests/test_human_gates.py` must include:

```python
import unittest

from powerbanana.human_gates import create_human_gate, resolve_human_gate


class HumanGateTests(unittest.TestCase):
    def test_gate_starts_open_and_decision_is_separate_record(self):
        gate = create_human_gate(
            gate_id="gate_001",
            banana_bunch_id="banana_bunch_001",
            reason="needs_clarification",
            prompt="Choose the metric.",
            allowed_decisions=["approve", "reject", "revise"],
        )
        decision = resolve_human_gate(gate, decision_id="decision_001", actor_id="actor://tenant_default/end_user/user_001", decision="approve")
        self.assertEqual(gate["status"], "open")
        self.assertEqual(decision["record_type"], "human_gate_decision")
        self.assertEqual(decision["decision"], "approve")

    def test_invalid_decision_is_rejected(self):
        gate = create_human_gate(
            gate_id="gate_001",
            banana_bunch_id="banana_bunch_001",
            reason="human_review",
            prompt="Approve report?",
            allowed_decisions=["approve", "reject"],
        )
        with self.assertRaises(ValueError):
            resolve_human_gate(gate, decision_id="decision_001", actor_id="actor://tenant_default/reviewer/rev_001", decision="change_policy")
```

- [ ] **Step 6.2: Implement Human Gate helpers**

Gate records are immutable after creation. Decisions are separate records and must not mutate the gate dict in place.

Required APIs:

| API | Required Behavior |
|---|---|
| `create_human_gate(...) -> dict` | Return `human_gate` record with `status: open`, `opened_at`, `allowed_decisions`, and `related_refs`. |
| `prompt_human_gate(gate: dict) -> dict` | Return a superseding gate-status view with `status: prompted`; do not mutate the original gate. |
| `resolve_human_gate(gate: dict, *, decision_id: str, actor_id: str, decision: str, decision_payload_ref: str | None = None) -> dict` | Return immutable `human_gate_decision` record. |
| `validate_gate_transition(previous: str, next_status: str) -> None` | Enforce the Human Gate state machine in this document. |

Decision records must contain:

```python
{
    "record_type": "human_gate_decision",
    "decision_id": "decision_001",
    "gate_ref": "human-gate://banana_bunch_001/gate_001",
    "actor_id": "actor://tenant_default/end_user/user_001",
    "decision": "approve",
    "decision_payload_ref": None,
    "created_at": "2026-06-19T00:00:00Z",
}
```

Rejected, expired, cancelled, and superseded gates cannot resume a Bunch in Phase C.

- [ ] **Step 6.3: Verify Task 6**

Run:

```powershell
python -m unittest tests.test_human_gates -v
```

Expected: PASS.

## Task 7: Phase B Recovery And Audit

**Files:**
- Create: `powerbanana/recovery.py`
- Create: `powerbanana/audit.py`
- Create: `tests/test_recovery_audit.py`

- [ ] **Step 7.1: Write recovery and audit tests**

`tests/test_recovery_audit.py` must include:

```python
import unittest

from powerbanana.audit import audit_summary, make_audit_record
from powerbanana.recovery import make_attempt_record, next_recovery_action


class RecoveryAuditTests(unittest.TestCase):
    def test_tool_error_retries_until_budget_then_needs_more_evidence(self):
        self.assertEqual(next_recovery_action("tool_error", attempt_number=1, max_attempts=2, idempotent=True), "retry")
        self.assertEqual(next_recovery_action("tool_error", attempt_number=2, max_attempts=2, idempotent=True), "needs_more_evidence")

    def test_security_error_requires_human_review_or_block(self):
        self.assertEqual(next_recovery_action("security_error", attempt_number=1, max_attempts=2, idempotent=True), "human_review")

    def test_attempt_record_contains_idempotency_key(self):
        record = make_attempt_record(
            attempt_id="attempt_001",
            banana_bunch_id="banana_bunch_001",
            task_ref="bunch-blackboard://banana_bunch_001/tasks/task_001",
            component_ref="skill://compute_grouped_metric@0.1.0",
            attempt_number=1,
            status="failed",
            error_ref="bunch-blackboard://banana_bunch_001/errors/error_001",
        )
        self.assertEqual(record["idempotency_key"], "banana_bunch_001:task_001:attempt_1")

    def test_audit_summary_omits_raw_payload(self):
        record = make_audit_record(
            audit_id="audit_001",
            banana_bunch_id="banana_bunch_001",
            action="tool_call_rejected",
            actor_id="actor://tenant_default/system_component/runtime",
            record_ref="bunch-blackboard://banana_bunch_001/errors/error_001",
            retention_class="security_audit",
            raw_payload={"rows": [{"private": "data"}]},
        )
        summary = audit_summary(record)
        self.assertNotIn("raw_payload", summary)
        self.assertEqual(summary["retention_class"], "security_audit")
```

- [ ] **Step 7.2: Implement recovery matrix and audit summaries**

Match the Error And Recovery Contract in `02-scenario-agnostic-runtime-contract-design.md`.

Required recovery mapping:

| Error Class | Retry Rule | Default Action |
|---|---|---|
| `user_input_error` | Never retry autonomously. | `needs_clarification` |
| `scenario_contract_error` | Never retry autonomously. | `block` |
| `permission_error` | Never retry autonomously. | `human_review` |
| `tool_error` | Retry only when `idempotent` and `attempt_number < max_attempts`. | `needs_more_evidence` after budget. |
| `evaluation_error` | Retry only when missing dependency can be produced; local MVP returns `block`. | `block` |
| `security_error` | Never retry autonomously. | `human_review` |
| `runtime_error` | Retry only when idempotent and storage state is safe; local MVP returns `failed` after budget. | `failed` |

Minimum audit actions:

| Audit Action | Retention Class |
|---|---|
| `scenario_bound` | `runtime_audit` |
| `tool_call_succeeded` | `runtime_audit` |
| `tool_call_rejected` | `security_audit` |
| `evaluation_aggregated` | `runtime_audit` |
| `human_gate_decision_recorded` | `runtime_audit` |
| `checkpoint_written` | `runtime_audit` |
| `final_report_published` | `business_evidence` |

`audit_summary()` must remove `raw_payload`, `payload`, `rows`, `raw_rows`, and `inline_payload` from exported summaries.

- [ ] **Step 7.3: Verify Task 7**

Run:

```powershell
python -m unittest tests.test_recovery_audit -v
```

Expected: PASS.

## Task 8: Phase B Replay Engine

**Files:**
- Create: `powerbanana/replay.py`
- Modify: `tests/test_event_store_replay.py`

- [ ] **Step 8.1: Add replay comparison test**

Append this test method to a `unittest.TestCase` class in `tests/test_event_store_replay.py`:

```python
from powerbanana.replay import build_replay_manifest, compare_replay_result


class ReplayComparisonTests(unittest.TestCase):
    def test_replay_comparison_matches_terminal_state(self):
        manifest = build_replay_manifest(
            replay_id="replay_001",
            banana_bunch_id="banana_bunch_001",
            source_refs=["bunch-blackboard://banana_bunch_001/events/event_001"],
            expected_terminal_state="completed",
        )
        result = compare_replay_result(
            replay_result_id="replay_result_001",
            manifest=manifest,
            reconstructed_terminal_state="completed",
            reconstructed_final_report_ref="artifact://banana_bunch_001/final_report/1",
        )
        self.assertTrue(result["matched"])
        self.assertFalse(result["external_calls_made"])
```

- [ ] **Step 8.2: Implement replay helpers**

Replay comparison must never call ToolGateway or read datasets. It compares refs and reconstructed terminal metadata only.

Required APIs:

| API | Required Behavior |
|---|---|
| `build_replay_manifest(...) -> dict` | Return refs-only manifest with `expected_terminal_state`, `source_refs`, `schema_version`, and `external_calls_allowed: false`. |
| `compare_replay_result(...) -> dict` | Return replay result with `matched`, `mismatch_reasons`, `external_calls_made: false`, and reconstructed refs. |

Mismatch reason ids:

| Reason Id | Meaning |
|---|---|
| `TERMINAL_STATE_MISMATCH` | Reconstructed terminal state differs from manifest. |
| `FINAL_REPORT_REF_MISSING` | Expected completed or partial state lacks a final or partial report ref. |
| `WARNING_REF_MISMATCH` | Reconstructed warning refs differ from manifest warning refs. |
| `EXTERNAL_CALL_ATTEMPTED` | Replay attempted to call a tool or external service; this must never happen in MVP tests. |

- [ ] **Step 8.3: Verify Phase B**

Run:

```powershell
python -m unittest tests.test_context_bundle tests.test_tool_policy tests.test_human_gates tests.test_recovery_audit tests.test_event_store_replay tests.test_checkpoints -v
python -m unittest discover -s tests
```

Expected: PASS.

## Task 8.5: Phase B Checkpoints

**Files:**
- Create: `powerbanana/checkpoints.py`
- Create: `tests/test_checkpoints.py`

- [ ] **Step 8.5.1: Write checkpoint tests**

`tests/test_checkpoints.py` must include:

```python
import unittest

from powerbanana.checkpoints import make_checkpoint, write_lifecycle_checkpoint


class CheckpointTests(unittest.TestCase):
    def test_checkpoint_contains_refs_only(self):
        checkpoint = make_checkpoint(
            checkpoint_id="checkpoint_001",
            banana_bunch_id="banana_bunch_001",
            lifecycle_state="ready",
            current_phase="planning",
            scenario_ref="scenario://sales_channel_analysis@0.1.0",
            evaluation_contract_ref="evaluation-contract://sales_channel_analysis_eval@0.1.0",
            latest_event_ref="bunch-blackboard://banana_bunch_001/events/event_001",
            latest_plan_ref="bunch-blackboard://banana_bunch_001/plans/plan_001",
            latest_report_ref=None,
            pending_human_gate_refs=[],
            evaluation_refs=[],
            next_action="wait_for_scheduler",
        )
        self.assertEqual(checkpoint["record_type"], "banana_bunch_checkpoint")
        self.assertNotIn("raw_rows", checkpoint)
        self.assertEqual(checkpoint["lifecycle_state"], "ready")

    def test_checkpoint_rejects_raw_payload(self):
        with self.assertRaises(ValueError):
            make_checkpoint(
                checkpoint_id="checkpoint_001",
                banana_bunch_id="banana_bunch_001",
                lifecycle_state="running",
                current_phase="tool_execution",
                scenario_ref="scenario://sales_channel_analysis@0.1.0",
                evaluation_contract_ref="evaluation-contract://sales_channel_analysis_eval@0.1.0",
                latest_event_ref="bunch-blackboard://banana_bunch_001/events/event_001",
                latest_plan_ref="bunch-blackboard://banana_bunch_001/plans/plan_001",
                latest_report_ref=None,
                pending_human_gate_refs=[],
                evaluation_refs=[],
                next_action="execute_next_node",
                raw_rows=[{"private": "data"}],
            )

    def test_lifecycle_checkpoint_validates_transition(self):
        checkpoint = write_lifecycle_checkpoint(
            checkpoint_id="checkpoint_002",
            banana_bunch_id="banana_bunch_001",
            previous_state="planning",
            next_state="ready",
            transition_reason="planner_evaluation_passed",
            scenario_ref="scenario://sales_channel_analysis@0.1.0",
            evaluation_contract_ref="evaluation-contract://sales_channel_analysis_eval@0.1.0",
            latest_event_ref="bunch-blackboard://banana_bunch_001/events/event_002",
            latest_plan_ref="bunch-blackboard://banana_bunch_001/plans/plan_001",
        )
        self.assertEqual(checkpoint["lifecycle_state"], "ready")
        self.assertEqual(checkpoint["transition_reason"], "planner_evaluation_passed")
```

- [ ] **Step 8.5.2: Implement checkpoint helpers**

Required APIs:

| API | Required Behavior |
|---|---|
| `make_checkpoint(...) -> dict` | Return `banana_bunch_checkpoint` with refs and lifecycle metadata only. |
| `write_lifecycle_checkpoint(...) -> dict` | Validate lifecycle transition and return a checkpoint record for the next state. |

Checkpoint records must not contain `raw_rows`, `rows`, `raw_business_data`, `inline_payload`, raw tool output, hidden reasoning, or business claims. They may contain only refs, lifecycle state, phase, next action, timestamps, and transition reason.

- [ ] **Step 8.5.3: Verify Checkpoints**

Run:

```powershell
python -m unittest tests.test_checkpoints -v
```

Expected: PASS.

## Task 9: Phase C Single-Bunch Runtime

**Files:**
- Create: `powerbanana/single_bunch_runtime.py`
- Create: `tests/test_single_bunch_mvp_slice.py`

- [ ] **Step 9.1: Write end-to-end MVP tests**

`tests/test_single_bunch_mvp_slice.py` must include:

```python
import unittest
from pathlib import Path

from powerbanana.single_bunch_runtime import run_reference_bunch


class SingleBunchMvpTests(unittest.TestCase):
    def test_reference_bunch_completes_with_evaluated_final_report(self):
        run_root = Path("runs/test_single_bunch")
        result = run_reference_bunch(
            dataset_path=Path("samples/sales_channels.csv"),
            question="Which channel has the highest revenue?",
            run_root=run_root,
            banana_bunch_id="banana_bunch_test_001",
        )
        self.assertEqual(result["lifecycle_state"], "completed")
        self.assertEqual(result["scenario_ref"], "scenario://sales_channel_analysis@0.1.0")
        self.assertEqual(result["evaluation_contract_ref"], "evaluation-contract://sales_channel_analysis_eval@0.1.0")
        self.assertIn("email", result["final_answer"].lower())
        self.assertEqual(result["strongest_gate_action"], "pass")
        self.assertTrue(result["final_report_ref"].startswith("artifact://banana_bunch_test_001/final_report/"))
        bunch_dir = run_root / "banana_bunch_test_001"
        self.assertTrue((bunch_dir / "event_store.jsonl").exists())
        self.assertTrue((bunch_dir / "final_report.json").exists())
        self.assertTrue((bunch_dir / "replay_manifest.json").exists())
        self.assertTrue((bunch_dir / "replay_result.json").exists())

    def test_reference_fixture_remains_non_production_selectable(self):
        result = run_reference_bunch(
            dataset_path=Path("samples/sales_channels.csv"),
            question="Which channel has the highest revenue?",
            run_root=Path("runs/test_single_bunch_guard"),
            banana_bunch_id="banana_bunch_test_002",
        )
        self.assertEqual(result["scenario_status"], "reference")
        self.assertFalse(result["planner_selectable"])
```

- [ ] **Step 9.2: Implement orchestration function**

Required function:

| Function | Required Behavior |
|---|---|
| `run_reference_bunch(*, dataset_path: Path, question: str, run_root: Path, banana_bunch_id: str | None = None) -> dict` | Execute the deterministic local reference workflow and return the final summary dict described by the MVP tests. |

Minimum flow:

1. Create identity and `bunch.created` event.
2. Bind reference Scenario Pack and Evaluation Contract.
3. Lint both contracts.
4. Build Context Bundle.
5. Freeze deterministic plan: read CSV, compute revenue by channel, assemble report.
6. Execute local CSV read through ToolGateway.
7. Execute local metric compute through ToolGateway.
8. Validate artifacts.
9. Aggregate evaluations.
10. Create draft report and final report artifacts.
11. Write lifecycle checkpoints for `planning`, `ready`, `running`, and `completed`.
12. Write replay manifest and replay result.
13. Export `final_report.json`, `replay_manifest.json`, and `replay_result.json` from accepted records.
14. Return final summary dict.

`run_reference_bunch()` must write the successful runtime record sequence listed earlier in this document. It must fail closed with `lifecycle_state: failed` only for runtime failures that prevent reliable record writing; unsupported input or contract failures should produce `blocked` or `planner_blocked` according to the evaluation aggregate.

Required final summary keys:

```python
{
    "banana_bunch_id": "banana_bunch_test_001",
    "lifecycle_state": "completed",
    "scenario_ref": "scenario://sales_channel_analysis@0.1.0",
    "evaluation_contract_ref": "evaluation-contract://sales_channel_analysis_eval@0.1.0",
    "scenario_status": "reference",
    "planner_selectable": False,
    "strongest_gate_action": "pass",
    "final_report_ref": "artifact://banana_bunch_test_001/final_report/1",
    "final_answer": "Email has the highest revenue at 1500.",
    "run_dir": "runs/test_single_bunch/banana_bunch_test_001",
}
```

- [ ] **Step 9.3: Verify Task 9**

Run:

```powershell
python -m unittest tests.test_single_bunch_mvp_slice -v
```

Expected: PASS.

## Task 10: CLI

**Files:**
- Create: `powerbanana/cli.py`
- Modify: `tests/test_single_bunch_mvp_slice.py`

- [ ] **Step 10.1: Add CLI smoke test**

Use `subprocess.run` in a `unittest.TestCase` class in `tests/test_single_bunch_mvp_slice.py`:

```python
import subprocess
import sys


class CliSmokeTests(unittest.TestCase):
    def test_cli_run_reference_outputs_final_report_ref(self):
        completed = subprocess.run(
            [
                sys.executable,
                "-m",
                "powerbanana.cli",
                "run-reference",
                "--dataset",
                "samples/sales_channels.csv",
                "--question",
                "Which channel has the highest revenue?",
            ],
            check=True,
            capture_output=True,
            text=True,
        )
        self.assertIn("final_report_ref=", completed.stdout)
        self.assertIn("email", completed.stdout.lower())
```

- [ ] **Step 10.2: Implement CLI**

CLI commands:

```text
python -m powerbanana.cli run-reference --dataset <path> --question <text> [--run-root runs]
```

Output format:

```text
banana_bunch_id=<id>
lifecycle_state=completed
final_report_ref=artifact://<id>/final_report/1
final_answer=<answer>
run_dir=runs/<id>
```

- [ ] **Step 10.3: Verify CLI**

Run:

```powershell
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected: prints `lifecycle_state=completed`, a `final_report_ref=artifact://<banana_bunch_id>/final_report/1`, and an answer naming `email`.

## Task 11: Final Regression And Search Guards

**Files:**
- No new files.

- [ ] **Step 11.1: Run full tests**

Run:

```powershell
python -m unittest discover -s tests
python -m unittest tests.test_runtime_contracts tests.test_event_store_replay tests.test_artifact_schemas tests.test_evaluation_aggregation tests.test_context_bundle tests.test_tool_policy tests.test_human_gates tests.test_recovery_audit tests.test_checkpoints tests.test_scenario_contracts tests.test_single_bunch_mvp_slice -v
```

Expected: PASS.

- [ ] **Step 11.2: Confirm forbidden capabilities are not enabled**

Run:

```powershell
rg -n "external_network_with_gate|write_with_gate|max_running_bunches|parallel|planner_selectable.*True|status.*enabled|external_http|requests\\.|urllib|socket" powerbanana tests -S
```

Expected: Matches are allowed only in constants, contract text, negative tests, or assertions that the reference fixture is not production-selectable.

- [ ] **Step 11.3: Confirm handoff docs match the current implementation state**

Run:

```powershell
rg -n "implementation directories are [a]bsent|Phase A.*Implement [n]ext|Phase A.*Execute [n]ext|Start with Phase [A]|where implementation files are [a]bsent|do not exist [y]et" docs -S
```

Expected: no active handoff instruction claims that `powerbanana/` or `tests/` are absent, and no active roadmap says Phase A is the next continuation step. `Expected: FAIL` text is allowed only inside from-scratch TDD reconstruction sections.

- [ ] **Step 11.4: Confirm runnable user path**

Run:

```powershell
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected:

```text
lifecycle_state=completed
final_report_ref=artifact://
final_answer=
```

The final answer must name `email` as the top revenue channel for the sample data.

- [ ] **Step 11.5: Confirm generated run files**

After the CLI command, inspect the newest `runs/<banana_bunch_id>/` directory.

Expected:

```text
event_store.jsonl
final_report.json
replay_manifest.json
replay_result.json
```

`event_store.jsonl` must contain records with these `record_family` values at least once: `runtime_event`, `blackboard_entry`, `artifact_payload`, `evaluation_aggregate`, `banana_bunch_checkpoint`, `replay_manifest`, `replay_result`, and `audit_record`.

- [ ] **Step 11.6: Write completion note**

The implementing agent's final response must include:

- Test commands run and whether they passed.
- CLI command run and the final answer.
- Generated run directory.
- Any limitations intentionally left out by this plan.
- Whether this was continuation work or from-scratch reconstruction.

## Acceptance Checklist

- [ ] All runtime records include required metadata.
- [ ] Event Store is append-only and rejects duplicate ids.
- [ ] Artifacts are validated before final report citation.
- [ ] Evaluation aggregation preserves strongest gate action.
- [ ] Context Bundles contain refs and trust labels, not raw business rows.
- [ ] ToolGateway allows only local read/compute policies.
- [ ] Human Gate decisions are separate records.
- [ ] Recovery attempts and audit summaries are append-only and safe by default.
- [ ] Replay comparison does not call tools or external services.
- [ ] Checkpoints are written for lifecycle transitions and contain refs only.
- [ ] ToolGateway records tool calls and rejects known error paths.
- [ ] Final report JSON and replay JSON files are generated from accepted records.
- [ ] Reference Scenario Pack remains `status: reference` and `planner_selectable: False`.
- [ ] CLI provides a local, directly runnable reference MVP.
- [ ] Full `unittest` discovery passes.
- [ ] Handoff docs describe the current implementation state accurately.
- [ ] Unsupported input and tool failures have either covered governed outcomes or are listed in the continuation backlog.
- [ ] Generated `runs/` artifacts are documented as derived local verification outputs.
- [ ] Completion notes include tests, CLI result, generated run directory, and intentional limitations.
