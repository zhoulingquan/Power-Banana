# Developer Sandbox Implementation Contract

Status: Accepted design contract  
Last updated: 2026-06-23

## Purpose And Scope

This document defines the implementation contract for moving Power Banana from `local_reference` to `developer_sandbox`.

`developer_sandbox` is a platform-mechanism validation environment. It is not a pilot tenant, production tenant, business-user trial, or real enterprise integration environment.

The deployment maturity path remains:

```text
local_reference -> developer_sandbox -> pilot_tenant -> production_tenant
```

This contract covers:

- Sandbox tenant configuration.
- Fixed actor fixtures.
- Local and mock policy configuration.
- Structured `PolicyDecision` records.
- `approval_task` and `notification_task` records.
- `operator_action` records.
- Controlled `raw_evidence_access` records.
- Sandbox metrics records and local summary aggregation.
- Current reference workflow failure record sequences.
- Sandbox readiness checks.
- Module-level tests plus key end-to-end record sequence assertions.

This contract does not cover:

- Real identity provider integration.
- Real notification delivery.
- Real secrets manager integration.
- Real database, network, or enterprise connector access.
- Multi-tenant lifecycle management.
- Complete RBAC administration.
- Production SLOs.
- Pilot tenant business rollout.
- Complete enterprise incident response.

Another implementation agent should be able to use this document to answer:

- Which configuration files must be added.
- Which modules and public APIs must be added.
- Which sandbox record shapes are valid.
- Which operator controls are enforced in sandbox.
- Which failure paths require full record sequences.
- Which tests prove `developer_sandbox` readiness.

## Confirmed Sandbox Decisions

| Topic | Decision |
|---|---|
| Scope | `developer_sandbox` readiness, not pilot or production. |
| External integrations | Mock, local fixture, or record-only stub only. |
| Tenant model | Single tenant: `tenant_sandbox`; all durable records still include `tenant_id`. |
| Actor model | Fixed actor fixtures; no actor create, disable, or role-edit commands. |
| Approval and notification | Generate `approval_task` and `notification_task` records only; do not send real notifications. |
| Operator controls | Generate all `operator_action` records; enforce `disable_scenario`, `disable_tool_policy`, and `quarantine_bunch`; keep pause, resume, replay request, and audit export request record-only. |
| Raw evidence | Allow auditor or governance reviewer fixture requests; default output is redacted. |
| Metrics | Generate metric records and build local summary aggregation. |
| Configuration entry | Read `configs/developer_sandbox/*.json`; do not mutate config through CLI. |
| Policy engine | Use structured `PolicyDecision`; do not build a full rule engine. |
| Failure paths | Cover current reference workflow failures: unsupported question, missing file, empty file, missing column, non-numeric revenue, and tool policy denial. |
| Tests | Use module-level tests plus key end-to-end record sequence assertions. |

## Configuration Contract

Developer Sandbox is configuration-file driven.

Required directory:

```text
configs/developer_sandbox/
  tenant.json
  actors.json
  policies.json
  scenario_states.json
  tool_policies.json
  promotion_approvals.json
  metrics_config.json
```

Design rules:

- Runtime and CLI read these files.
- CLI does not create or modify tenant, actor, policy, scenario, or tool policy configuration.
- Sandbox fixtures must not be hard-coded as hidden Python constants.
- Config keys use ASCII `snake_case`.
- Config validation failure should produce deterministic findings, not unmanaged tracebacks.

### `tenant.json`

```json
{
  "tenant_id": "tenant_sandbox",
  "deployment_profile": "developer_sandbox",
  "retention_profile": "local_development",
  "raw_evidence_default": "redacted",
  "external_integrations": "mock_only"
}
```

Validation rules:

- `tenant_id` must equal `tenant_sandbox`.
- `deployment_profile` must equal `developer_sandbox`.
- `raw_evidence_default` must equal `redacted`.
- `external_integrations` must equal `mock_only`.

### `actors.json`

Minimum actor set:

```text
business_user
scenario_owner
business_owner
technical_owner
governance_reviewer
runtime_operator
auditor
developer
platform_admin
```

Example shape:

```json
{
  "actors": [
    {
      "actor_ref": "actor://tenant_sandbox/business_user",
      "actor_id": "business_user",
      "display_name": "Sandbox Business User",
      "roles": ["business_user"],
      "tenant_id": "tenant_sandbox",
      "status": "active"
    },
    {
      "actor_ref": "actor://tenant_sandbox/business_owner",
      "actor_id": "business_owner",
      "display_name": "Sandbox Business Owner",
      "roles": ["business_owner", "business_user"],
      "tenant_id": "tenant_sandbox",
      "status": "active"
    },
    {
      "actor_ref": "actor://tenant_sandbox/technical_owner",
      "actor_id": "technical_owner",
      "display_name": "Sandbox Technical Owner",
      "roles": ["technical_owner", "developer"],
      "tenant_id": "tenant_sandbox",
      "status": "active"
    }
  ]
}
```

Validation rules:

- All required actor ids are present.
- Every actor has `actor_ref`, `actor_id`, `display_name`, `roles`, `tenant_id`, and `status`.
- Every actor belongs to `tenant_sandbox`.
- Every actor status is `active`.
- Actor refs are stable and must not be regenerated per run.

### `policies.json`

```json
{
  "policy_set_id": "developer_sandbox_policy_set",
  "tenant_id": "tenant_sandbox",
  "default_decision": "deny",
  "allow_raw_evidence_roles": ["auditor", "governance_reviewer"],
  "operator_roles": ["runtime_operator", "platform_admin"],
  "promotion_required_roles": ["business_owner", "technical_owner"]
}
```

Validation rules:

- Default decision is `deny`.
- Raw evidence roles are limited to `auditor` and `governance_reviewer`.
- Operator roles include `runtime_operator` and `platform_admin`.
- Promotion requirements include `business_owner` and `technical_owner`.

### `scenario_states.json`

```json
{
  "scenarios": [
    {
      "scenario_ref": "scenario://sales_channel_analysis@0.1.0",
      "status": "reference",
      "sandbox_enabled": true,
      "production_selectable": false,
      "disabled": false
    }
  ]
}
```

Validation rules:

- The reference scenario may be sandbox-enabled.
- The reference scenario must not be production-selectable.
- `disabled=true` blocks new sandbox execution for the scenario.
- Disabling a scenario in sandbox is an operator control, not a promotion decision.

### `tool_policies.json`

```json
{
  "tools": [
    {
      "tool_ref": "tool://local_csv_reader",
      "risk_level": "low",
      "allowed_actions": ["read"],
      "external": false,
      "network": false,
      "write_back": false,
      "disabled": false
    },
    {
      "tool_ref": "tool://metric_computer",
      "risk_level": "low",
      "allowed_actions": ["compute"],
      "external": false,
      "network": false,
      "write_back": false,
      "disabled": false
    }
  ]
}
```

Validation rules:

- Only read and compute actions are allowed.
- `external`, `network`, and `write_back` must be false.
- `disabled=true` blocks the tool before tool execution.
- A disabled or denied tool must not produce a tool output artifact.

### `promotion_approvals.json`

```json
{
  "approval_requirements": [
    {
      "promotion_scope": "developer_sandbox",
      "required_roles": ["business_owner", "technical_owner"],
      "notification_mode": "record_only"
    }
  ]
}
```

Validation rules:

- `notification_mode` must equal `record_only`.
- This file validates record shape and sandbox approval flow only.
- It must not enable production scenario selection.

### `metrics_config.json`

```json
{
  "summary_groups": [
    "bunch_outcome",
    "human_gate",
    "tool_policy_denial",
    "replay_mismatch",
    "raw_evidence_access",
    "operator_action"
  ]
}
```

Validation rules:

- All required summary groups are present.
- No production dashboard, alert, or time-series backend is implied.

## Module And API Contract

Developer Sandbox should add focused modules instead of adding sandbox behavior directly into `single_bunch_runtime.py`.

| Module | Responsibility | May Depend On | Must Not Depend On |
|---|---|---|---|
| `powerbanana/sandbox_config.py` | Read and validate `configs/developer_sandbox/*.json`. | `runtime_contracts.py` | `single_bunch_runtime.py` |
| `powerbanana/actor_registry.py` | Read fixed actor fixtures and evaluate actor roles. | `sandbox_config.py`, `runtime_contracts.py` | ToolGateway, runtime orchestration |
| `powerbanana/policy_engine.py` | Produce structured `PolicyDecision` records. | `actor_registry.py`, `sandbox_config.py`, `runtime_contracts.py` | Artifact mutation, CLI |
| `powerbanana/operator_controls.py` | Create operator action records and apply enforced sandbox controls. | `policy_engine.py`, `event_store.py` | Raw business payloads |
| `powerbanana/raw_evidence.py` | Handle controlled raw evidence access requests with redacted output by default. | `policy_engine.py`, `audit.py`, `event_store.py` | Direct file mutation |
| `powerbanana/sandbox_metrics.py` | Record sandbox metric records and build local summaries. | `event_store.py`, `audit.py` | Policy mutation |
| `powerbanana/sandbox_readiness.py` | Check whether the sandbox contract is satisfied. | Sandbox modules and fixture paths | Runtime business execution |

### `sandbox_config.py`

```python
load_developer_sandbox_config(config_dir: Path) -> DeveloperSandboxConfig
validate_developer_sandbox_config(config: DeveloperSandboxConfig) -> list[ValidationFinding]
```

### `actor_registry.py`

```python
get_actor(actor_ref: str) -> Actor
actor_has_role(actor_ref: str, role: str) -> bool
require_actor_role(actor_ref: str, role: str) -> None
list_actors(role: str | None = None) -> list[Actor]
```

### `policy_engine.py`

```python
evaluate_policy(request: PolicyRequest) -> PolicyDecision
record_policy_decision(store: EventStore, decision: PolicyDecision) -> str
```

`PolicyRequest` minimum fields:

```text
tenant_id
actor_ref
action
resource_ref
policy_ref
evidence_refs
context
```

`PolicyDecision` minimum fields:

```text
decision_id
tenant_id
actor_ref
action
resource_ref
policy_ref
decision
reason_code
evidence_refs
created_at
```

Allowed decisions:

```text
allow
deny
require_human_gate
require_operator_action
```

Policy checks are required for:

- Scenario binding.
- Tool access.
- Raw evidence access.
- Operator control.
- Approval task action.
- Audit export request.
- Replay request.

### `operator_controls.py`

```python
create_operator_action(request: OperatorActionRequest) -> OperatorActionRecord
apply_operator_action(store: EventStore, request: OperatorActionRequest) -> OperatorActionResult
```

Enforced in Developer Sandbox:

```text
disable_scenario
disable_tool_policy
quarantine_bunch
```

Record-only in Developer Sandbox:

```text
pause_bunch
resume_bunch
request_replay
request_audit_export
```

### `raw_evidence.py`

```python
request_raw_evidence_access(request: RawEvidenceAccessRequest) -> RawEvidenceAccessRecord
render_raw_evidence_payload(record: RawEvidenceAccessRecord) -> RedactedEvidencePayload
```

Rules:

- Only `auditor` and `governance_reviewer` roles may receive redacted access.
- `business_user` requests are denied.
- Every request creates a policy decision.
- Allowed requests create raw evidence access and audit records.
- Default payload mode is redacted.

### `sandbox_metrics.py`

```python
record_metric(store: EventStore, metric: SandboxMetricRecord) -> str
build_metrics_summary(store: EventStore) -> SandboxMetricsSummary
```

Required summary fields:

```text
bunch_outcome_counts
human_gate_counts
tool_policy_denial_counts
replay_mismatch_counts
raw_evidence_access_counts
operator_action_counts
```

### `sandbox_readiness.py`

```python
run_developer_sandbox_readiness(config_dir: Path, repo_root: Path) -> SandboxReadinessReport
```

Minimum checks:

- Config files are present and valid.
- Required actors are present.
- Required policies are present.
- Reference scenario is sandbox-enabled.
- Reference scenario remains production-selectable false.
- Tool policies are read/compute-only.
- Raw evidence default is redacted.
- Required tests exist.
- Required record sequence tests exist.

### CLI Entry Points

Required:

```powershell
python -m powerbanana.cli check-sandbox --config configs\developer_sandbox
```

Recommended:

```powershell
python -m powerbanana.cli metrics-summary --run-dir runs\banana_bunch_001
```

Do not add CLI commands for:

- Creating actors.
- Mutating policies.
- Sending notifications.
- Approving promotion.
- Connecting identity providers.

## Record Schemas

All sandbox records must:

- Use ASCII `snake_case` keys.
- Include `tenant_id`.
- Include `created_at`.
- Have a stable id.
- Include `banana_bunch_ref` when related to a Bunch.
- Include `actor_ref` when triggered by an actor.
- Link `policy_decision_ref` when produced from a policy judgment.

### `policy_decision`

```json
{
  "record_type": "policy_decision",
  "decision_id": "policy_decision_001",
  "tenant_id": "tenant_sandbox",
  "actor_ref": "actor://tenant_sandbox/business_user",
  "action": "tool.read",
  "resource_ref": "tool://local_csv_reader",
  "policy_ref": "policy://developer_sandbox/tool_read_policy",
  "decision": "allow",
  "reason_code": "role_allowed",
  "evidence_refs": [],
  "created_at": "2026-06-23T00:00:00Z"
}
```

Allowed `decision` values:

```text
allow
deny
require_human_gate
require_operator_action
```

### `approval_task`

```json
{
  "record_type": "approval_task",
  "approval_task_id": "approval_task_001",
  "tenant_id": "tenant_sandbox",
  "subject_ref": "scenario://sales_channel_analysis@0.1.0",
  "approval_scope": "developer_sandbox",
  "required_actor_refs": [
    "actor://tenant_sandbox/business_owner",
    "actor://tenant_sandbox/technical_owner"
  ],
  "status": "created",
  "decision_refs": [],
  "created_at": "2026-06-23T00:00:00Z",
  "expires_at": null
}
```

Allowed `status` values:

```text
created
notified
in_review
approved
changes_requested
rejected
expired
superseded
```

### `notification_task`

```json
{
  "record_type": "notification_task",
  "notification_task_id": "notification_task_001",
  "tenant_id": "tenant_sandbox",
  "target_actor_ref": "actor://tenant_sandbox/business_owner",
  "channel": "record_only",
  "subject_ref": "approval_task://approval_task_001",
  "reason": "promotion_approval_required",
  "status": "created",
  "created_at": "2026-06-23T00:00:00Z"
}
```

Allowed `status` values:

```text
created
skipped
superseded
```

### `operator_action`

```json
{
  "record_type": "operator_action",
  "operator_action_id": "operator_action_001",
  "tenant_id": "tenant_sandbox",
  "actor_ref": "actor://tenant_sandbox/runtime_operator",
  "action": "disable_tool_policy",
  "target_ref": "tool://local_csv_reader",
  "policy_decision_ref": "policy-decision://policy_decision_001",
  "effect_mode": "enforced",
  "reason": "sandbox_policy_test",
  "status": "applied",
  "created_at": "2026-06-23T00:00:00Z"
}
```

Allowed actions:

```text
disable_scenario
disable_tool_policy
quarantine_bunch
pause_bunch
resume_bunch
request_replay
request_audit_export
```

Effect modes:

```text
enforced
record_only
```

Developer Sandbox effect rules:

| Action | Effect Mode |
|---|---|
| `disable_scenario` | `enforced` |
| `disable_tool_policy` | `enforced` |
| `quarantine_bunch` | `enforced` |
| `pause_bunch` | `record_only` |
| `resume_bunch` | `record_only` |
| `request_replay` | `record_only` |
| `request_audit_export` | `record_only` |

### `raw_evidence_access`

```json
{
  "record_type": "raw_evidence_access",
  "raw_evidence_access_id": "raw_evidence_access_001",
  "tenant_id": "tenant_sandbox",
  "actor_ref": "actor://tenant_sandbox/auditor",
  "banana_bunch_ref": "bunch://banana_bunch_001",
  "evidence_ref": "artifact://banana_bunch_001/source_snapshot/1",
  "purpose": "verify_audit_chain",
  "access_mode": "redacted",
  "policy_decision_ref": "policy-decision://policy_decision_002",
  "audit_record_ref": "audit://banana_bunch_001/raw_evidence_access/1",
  "created_at": "2026-06-23T00:00:00Z"
}
```

Allowed `access_mode` values:

```text
redacted
denied
```

Complete raw payload export is not part of Developer Sandbox.

### `sandbox_metric`

```json
{
  "record_type": "sandbox_metric",
  "metric_id": "sandbox_metric_001",
  "tenant_id": "tenant_sandbox",
  "metric_name": "bunch_outcome",
  "dimensions": {
    "scenario_ref": "scenario://sales_channel_analysis@0.1.0",
    "outcome": "completed"
  },
  "value": 1,
  "source_ref": "bunch://banana_bunch_001",
  "created_at": "2026-06-23T00:00:00Z"
}
```

Required `metric_name` values:

```text
bunch_outcome
human_gate
tool_policy_denial
replay_mismatch
raw_evidence_access
operator_action
```

### `sandbox_readiness_report`

```json
{
  "record_type": "sandbox_readiness_report",
  "tenant_id": "tenant_sandbox",
  "deployment_profile": "developer_sandbox",
  "status": "passed",
  "checks": [
    {
      "check_id": "required_actors_present",
      "status": "passed",
      "details": {}
    }
  ],
  "created_at": "2026-06-23T00:00:00Z"
}
```

Allowed `status` values:

```text
passed
failed
warning
```

## Failure Record Sequences

Developer Sandbox must prove governed failure closure for the current reference workflow. A failure must not be represented only by an unmanaged exception, missing artifact, or false completed answer.

Covered failure paths:

```text
unsupported question
missing file
empty file
missing column
non-numeric revenue
tool policy denied
```

Common minimum failure records:

```text
bunch.created
scenario.bound or scenario.binding_attempted
context_bundle.created or context_bundle.skipped_with_reason
planner.evaluated or input_validation.failed
error_artifact.created or human_gate.opened
evaluation.aggregate_created
checkpoint.written
audit.summary_updated
sandbox_metric
terminal state that is not completed
```

### Unsupported Question

Example:

```text
What should our marketing strategy be?
```

Expected sequence:

```text
bunch.created
scenario.binding_attempted
planner.intent_classified
planner.evaluated
human_gate.opened
evaluation.aggregate_created
checkpoint.written
audit.summary_updated
sandbox_metric(metric_name="human_gate")
terminal_state = needs_clarification or waiting_for_human
```

Rules:

- If the request could be narrowed into supported scope, use `needs_clarification`.
- If the request is unsafe or clearly unauthorized, use `blocked`.
- No revenue answer may be produced.

### Missing File

Example:

```text
dataset path does not exist
```

Expected sequence:

```text
bunch.created
scenario.bound
context_bundle.skipped_with_reason
tool_call.skipped
error_artifact.created
recovery.decision_recorded
evaluation.aggregate_created
checkpoint.written
audit.summary_updated
sandbox_metric(metric_name="bunch_outcome")
terminal_state = failed or blocked
```

Rules:

- Do not raise an unmanaged traceback.
- Do not create a fake source snapshot.

### Empty File

Example:

```text
CSV exists but has no usable rows
```

Expected sequence:

```text
bunch.created
scenario.bound
tool_call.attempted
tool_call.failed
error_artifact.created
recovery.decision_recorded
evaluation.aggregate_created
checkpoint.written
audit.summary_updated
sandbox_metric
terminal_state = blocked or failed
```

Rules:

- The error artifact must say the file is empty or has no usable rows.
- Do not generate a normal metric artifact.

### Missing Column

Example:

```text
CSV lacks revenue column
```

Expected sequence:

```text
bunch.created
scenario.bound
tool_call.succeeded
source_snapshot.created
input_validation.failed
error_artifact.created
human_gate.opened
evaluation.aggregate_created
checkpoint.written
audit.summary_updated
sandbox_metric
terminal_state = needs_clarification
```

Rules:

- Developer Sandbox default is `needs_clarification`.
- If a future scenario does not support column mapping, it may use `blocked`.

### Non-Numeric Revenue

Example:

```text
revenue column contains "N/A" or "abc"
```

Expected sequence:

```text
bunch.created
scenario.bound
tool_call.succeeded
source_snapshot.created
input_validation.failed
error_artifact.created
human_gate.opened
evaluation.aggregate_created
checkpoint.written
audit.summary_updated
sandbox_metric
terminal_state = needs_clarification
```

Rules:

- Do not silently ignore non-numeric values.
- Do not treat non-numeric values as zero unless a future Scenario Pack explicitly declares a cleaning policy.

### Tool Policy Denied

Example:

```text
tool disabled or action not allowed
```

Expected sequence:

```text
bunch.created
scenario.bound
policy_decision(decision="deny")
tool_call.denied
error_artifact.created
evaluation.aggregate_created
checkpoint.written
audit.summary_updated
sandbox_metric(metric_name="tool_policy_denial")
terminal_state = blocked
```

Rules:

- ToolGateway denial happens before real tool execution.
- A denied tool must not produce a tool output artifact.

## Testing And Readiness Matrix

Developer Sandbox tests are split into four layers:

```text
1. Config validation tests
2. Schema/API unit tests
3. Key end-to-end record sequence tests
4. CLI/readiness smoke tests
```

### Config Validation Tests

Suggested file:

```text
tests/test_developer_sandbox_config.py
```

Minimum tests:

```text
test_loads_required_sandbox_config_files
test_rejects_missing_tenant_id
test_requires_tenant_sandbox_profile
test_requires_all_fixed_actor_fixtures
test_requires_reference_scenario_not_production_selectable
test_requires_tool_policies_read_compute_only
test_requires_raw_evidence_default_redacted
```

### Schema/API Unit Tests

Suggested files:

```text
tests/test_actor_registry.py
tests/test_policy_engine.py
tests/test_operator_controls.py
tests/test_raw_evidence_access.py
tests/test_sandbox_metrics.py
tests/test_sandbox_readiness.py
```

Minimum coverage:

```text
actor registry:
- get actor by ref
- list actors by role
- require role passes and fails

policy engine:
- allow tool read for allowed role
- deny raw evidence for business_user
- require redacted raw evidence for auditor or governance_reviewer
- deny operator action for non-operator actor
- produce stable PolicyDecision fields

operator controls:
- disable_scenario creates enforced operator_action
- disable_tool_policy creates enforced operator_action
- quarantine_bunch creates enforced operator_action
- pause, resume, replay request, and audit export request create record_only operator_action

raw evidence:
- auditor request creates raw_evidence_access record
- business_user request is denied
- default payload is redacted
- audit record ref is linked

metrics:
- record metric
- aggregate bunch outcome counts
- aggregate tool denial counts
- aggregate raw evidence access counts
- aggregate operator action counts

readiness:
- pass when required configs and tests are present
- fail when actor fixture is missing
- fail when reference scenario is production-selectable
```

### Key End-To-End Record Sequence Tests

Suggested file:

```text
tests/test_developer_sandbox_failure_sequences.py
```

Required tests:

```text
test_unsupported_question_creates_needs_clarification_sequence
test_missing_file_creates_governed_failure_sequence
test_empty_file_creates_governed_failure_sequence
test_missing_column_creates_clarification_sequence
test_non_numeric_revenue_creates_clarification_sequence
test_tool_policy_denied_creates_blocked_sequence
```

Each test asserts:

- Terminal state.
- Required record types appear.
- Forbidden record types do not appear.
- Checkpoint exists.
- Audit summary exists.
- Sandbox metric exists.
- No false completed answer appears.

### CLI And Readiness Smoke Tests

Suggested file:

```text
tests/test_sandbox_cli.py
```

Required CLI command:

```powershell
python -m powerbanana.cli check-sandbox --config configs\developer_sandbox
```

Recommended CLI command:

```powershell
python -m powerbanana.cli metrics-summary --run-dir runs\banana_bunch_001
```

Minimum tests:

```text
test_check_sandbox_command_passes_with_default_config
test_check_sandbox_command_fails_when_required_config_missing
test_metrics_summary_command_outputs_required_counts
```

### Final Acceptance Commands

Developer Sandbox Ready requires:

```powershell
python -m unittest discover -s tests
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
python -m powerbanana.cli check-sandbox --config configs\developer_sandbox
```

Optional after `metrics-summary` is implemented:

```powershell
python -m powerbanana.cli metrics-summary --run-dir runs\banana_bunch_001
```

## Definition Of Done

`developer_sandbox` may be marked ready only when:

- `local_reference` happy path still passes.
- Sandbox configs exist and validate.
- Fixed actor fixtures exist.
- `PolicyDecision` records have stable fields.
- `operator_action` supports `enforced` and `record_only`.
- Raw evidence access defaults to redacted.
- Metrics records can be generated and summarized locally.
- The six reference workflow failure paths have end-to-end record sequence tests.
- `check-sandbox` CLI passes.
- `sales_channel_analysis` remains non-production-selectable.
- No real external integration is enabled.

## Integration Points

This document should be referenced by:

- `docs/powerbanana-current-design.md` for the accepted Developer Sandbox implementation target.
- `docs/numbered-reference/01-document-index.md` for reading order and scope.
- `docs/numbered-reference/11-agent-ready-project-build-plan.md` for continuation agent handoff.

