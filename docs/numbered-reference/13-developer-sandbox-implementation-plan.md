# Developer Sandbox Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the `developer_sandbox` hardening layer on top of the current local Power Banana `local_reference` MVP without enabling pilot or production behavior.

**Architecture:** Keep the existing Single-Bunch runtime as the local happy-path baseline. Add Developer Sandbox as a configuration-driven layer made of focused modules for config loading, actor lookup, policy decisions, operator controls, raw evidence access, metrics, readiness checks, and governed failure closure. Extend existing runtime and CLI surfaces only where the sandbox contract needs an explicit entrypoint or failure sequence.

**Tech Stack:** Python 3.11+, standard library only: `argparse`, `copy`, `csv`, `dataclasses` if useful, `json`, `pathlib`, `shutil`, `subprocess`, `tempfile`, `unittest`; package name `powerbanana`; test runner `python -m unittest`.

## Global Constraints

- Normative contract: `docs/numbered-reference/12-developer-sandbox-implementation-contract.md`.
- Current authority: `docs/powerbanana-current-design.md`.
- Preserve the current `local_reference` happy path after every task.
- Do not add pilot tenant, production tenant, real identity provider, real notification delivery, real secrets manager, network tools, database connectors, web server, queue service, or multi-tenant lifecycle management.
- Keep `sales_channel_analysis` non-production-selectable.
- Keep all external integrations local, mock, or record-only.
- Use config files under `configs/developer_sandbox/`; do not hide sandbox fixture values only inside runtime Python constants.
- Use ASCII `snake_case` keys for persisted records and configuration.
- Config validation failures return deterministic findings rather than unmanaged tracebacks.
- Raw evidence access defaults to `redacted`.
- `disable_scenario`, `disable_tool_policy`, and `quarantine_bunch` are enforced in Developer Sandbox; `pause_bunch`, `resume_bunch`, `request_replay`, and `request_audit_export` are record-only.
- A denied or disabled tool must not produce a tool output artifact.
- Failure sequence tests must prove records, terminal state, audit summary, checkpoint, and sandbox metric; checking only exception type is not enough.
- The workspace may not be a git repository. Commit steps are omitted; if an implementation agent works in a git repo, commit after each task with a concise message.

---

## Implementation Status

Status: Accepted implementation plan, upgraded to agent-ready handoff  
Last updated: 2026-07-01

The repository currently has the `local_reference` implementation under `powerbanana/`, tests under `tests/`, deterministic sample data under `samples/`, and generated local runs under `runs/`. Developer Sandbox files are not present yet. This plan starts from that baseline and adds the next hardening layer.

Baseline commands that must pass before editing behavior:

```powershell
python -m unittest discover -s tests
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected baseline result:

```text
Ran 53 tests ... OK
lifecycle_state=completed
final_answer=Email has the highest revenue at 1500.
```

## File Map

Create these configuration files:

| Path | Responsibility |
|---|---|
| `configs/developer_sandbox/tenant.json` | Single sandbox tenant profile. |
| `configs/developer_sandbox/actors.json` | Fixed actor fixtures and roles. |
| `configs/developer_sandbox/policies.json` | Sandbox policy role lists and default denial. |
| `configs/developer_sandbox/scenario_states.json` | Reference scenario sandbox state and production-selectable guard. |
| `configs/developer_sandbox/tool_policies.json` | Local read/compute-only tool policy state. |
| `configs/developer_sandbox/promotion_approvals.json` | Record-only promotion approval requirements. |
| `configs/developer_sandbox/metrics_config.json` | Required metric summary groups. |

Create these runtime modules:

| Path | Responsibility |
|---|---|
| `powerbanana/sandbox_config.py` | Load and validate sandbox JSON config. |
| `powerbanana/actor_registry.py` | Query fixed actors and role membership. |
| `powerbanana/policy_engine.py` | Produce structured `policy_decision` records. |
| `powerbanana/operator_controls.py` | Produce and apply sandbox operator action records. |
| `powerbanana/raw_evidence.py` | Gate raw evidence access and render redacted payloads. |
| `powerbanana/sandbox_metrics.py` | Write sandbox metrics and aggregate local summaries. |
| `powerbanana/sandbox_readiness.py` | Evaluate Developer Sandbox readiness. |

Modify these existing modules:

| Path | Modification |
|---|---|
| `powerbanana/event_store.py` | Add `append_record()` and sandbox record id fields. |
| `powerbanana/single_bunch_runtime.py` | Add governed failure closure and optional `sandbox_config_dir`. |
| `powerbanana/cli.py` | Add `check-sandbox` and `metrics-summary` commands. |

Create these tests:

| Path | Responsibility |
|---|---|
| `tests/test_developer_sandbox_config.py` | Config fixture and validation tests. |
| `tests/test_actor_registry.py` | Actor lookup and role checks. |
| `tests/test_policy_engine.py` | PolicyDecision shape and allow/deny rules. |
| `tests/test_operator_controls.py` | Operator action effect modes and authorization. |
| `tests/test_raw_evidence_access.py` | Redacted raw evidence access and denial. |
| `tests/test_sandbox_metrics.py` | Metric recording and summary aggregation. |
| `tests/test_sandbox_readiness.py` | Readiness report checks. |
| `tests/test_sandbox_cli.py` | CLI smoke tests for sandbox commands. |
| `tests/test_developer_sandbox_failure_sequences.py` | End-to-end governed failure records. |

## Shared Interfaces

Use plain dict records for this pass. Type names in `12-developer-sandbox-implementation-contract.md` such as `PolicyDecision` and `OperatorActionRecord` are record shapes, not required classes.

Shared constants:

```python
SANDBOX_TENANT_ID = "tenant_sandbox"
SANDBOX_PROFILE = "developer_sandbox"
SANDBOX_CREATED_AT = "2026-06-23T00:00:00Z"
REFERENCE_SCENARIO_REF = "scenario://sales_channel_analysis@0.1.0"
LOCAL_CSV_READER_REF = "tool://local_csv_reader@0.1.0"
LOCAL_METRIC_COMPUTE_REF = "tool://local_metric_compute@0.1.0"
```

Validation finding shape:

```python
{
    "check_id": "tenant_id_present",
    "status": "failed",
    "message": "tenant_id is required",
}
```

All sandbox records must include:

```python
{
    "record_family": "<sandbox_family>",
    "record_type": "<sandbox_record_type>",
    "record_id": "<stable_id>",
    "schema_version": "0.1.0",
    "tenant_id": "tenant_sandbox",
    "actor_id": "actor://tenant_sandbox/system_component/sandbox",
    "correlation_id": "corr_sandbox",
    "causation_id": "manual",
    "visibility": "sandbox_private",
    "created_at": "2026-06-23T00:00:00Z",
}
```

EventStore appendability rules:

- A sandbox record without `banana_bunch_id` must set `scope: "trunk"` so existing metadata validation does not treat it as Bunch-owned.
- A sandbox record tied to a Bunch should include both `banana_bunch_id` and the contract-level ref field such as `banana_bunch_ref`.
- Records appended through `EventStore.append_record()` must satisfy the existing `validate_record()` metadata requirements in `powerbanana/event_store.py`.

## Task 0: Baseline Verification

**Files:**
- No file changes.

**Interfaces:**
- Consumes: current `powerbanana` package and `samples/sales_channels.csv`.
- Produces: confidence that later failures are introduced by the task under review.

- [ ] **Step 0.1: Run full baseline tests**

Run:

```powershell
python -m unittest discover -s tests
```

Expected: PASS with 53 tests.

- [ ] **Step 0.2: Run local reference CLI**

Run:

```powershell
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected:

```text
banana_bunch_id=banana_bunch_001
lifecycle_state=completed
final_report_ref=artifact://banana_bunch_001/final_report/1
final_answer=Email has the highest revenue at 1500.
run_dir=runs\banana_bunch_001
```

Stop if either command fails for reasons unrelated to this plan.

## Task 1: Sandbox Config Files And Loader

**Files:**
- Create: `configs/developer_sandbox/tenant.json`
- Create: `configs/developer_sandbox/actors.json`
- Create: `configs/developer_sandbox/policies.json`
- Create: `configs/developer_sandbox/scenario_states.json`
- Create: `configs/developer_sandbox/tool_policies.json`
- Create: `configs/developer_sandbox/promotion_approvals.json`
- Create: `configs/developer_sandbox/metrics_config.json`
- Create: `powerbanana/sandbox_config.py`
- Test: `tests/test_developer_sandbox_config.py`

**Interfaces:**
- Produces: `load_developer_sandbox_config(config_dir: Path) -> dict`
- Produces: `validate_developer_sandbox_config(config: dict) -> list[dict]`
- Produces: `REQUIRED_CONFIG_FILES: tuple[str, ...]`
- Later tasks consume the returned config dict keys: `tenant`, `actors`, `policies`, `scenario_states`, `tool_policies`, `promotion_approvals`, `metrics_config`.

- [ ] **Step 1.1: Create exact config fixtures**

`configs/developer_sandbox/tenant.json`:

```json
{
  "tenant_id": "tenant_sandbox",
  "deployment_profile": "developer_sandbox",
  "retention_profile": "local_development",
  "raw_evidence_default": "redacted",
  "external_integrations": "mock_only"
}
```

`configs/developer_sandbox/actors.json`:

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
      "actor_ref": "actor://tenant_sandbox/scenario_owner",
      "actor_id": "scenario_owner",
      "display_name": "Sandbox Scenario Owner",
      "roles": ["scenario_owner"],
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
    },
    {
      "actor_ref": "actor://tenant_sandbox/governance_reviewer",
      "actor_id": "governance_reviewer",
      "display_name": "Sandbox Governance Reviewer",
      "roles": ["governance_reviewer"],
      "tenant_id": "tenant_sandbox",
      "status": "active"
    },
    {
      "actor_ref": "actor://tenant_sandbox/runtime_operator",
      "actor_id": "runtime_operator",
      "display_name": "Sandbox Runtime Operator",
      "roles": ["runtime_operator"],
      "tenant_id": "tenant_sandbox",
      "status": "active"
    },
    {
      "actor_ref": "actor://tenant_sandbox/auditor",
      "actor_id": "auditor",
      "display_name": "Sandbox Auditor",
      "roles": ["auditor"],
      "tenant_id": "tenant_sandbox",
      "status": "active"
    },
    {
      "actor_ref": "actor://tenant_sandbox/developer",
      "actor_id": "developer",
      "display_name": "Sandbox Developer",
      "roles": ["developer"],
      "tenant_id": "tenant_sandbox",
      "status": "active"
    },
    {
      "actor_ref": "actor://tenant_sandbox/platform_admin",
      "actor_id": "platform_admin",
      "display_name": "Sandbox Platform Admin",
      "roles": ["platform_admin", "runtime_operator"],
      "tenant_id": "tenant_sandbox",
      "status": "active"
    }
  ]
}
```

`configs/developer_sandbox/policies.json`:

```json
{
  "policy_set_id": "developer_sandbox_policy_set",
  "tenant_id": "tenant_sandbox",
  "default_decision": "deny",
  "allow_tool_roles": ["business_user", "developer", "runtime_operator", "platform_admin"],
  "allow_raw_evidence_roles": ["auditor", "governance_reviewer"],
  "operator_roles": ["runtime_operator", "platform_admin"],
  "promotion_required_roles": ["business_owner", "technical_owner"]
}
```

`configs/developer_sandbox/scenario_states.json`:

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

`configs/developer_sandbox/tool_policies.json`:

```json
{
  "tools": [
    {
      "tool_ref": "tool://local_csv_reader@0.1.0",
      "tool_id": "local_csv_reader",
      "policy_version": "0.1.0",
      "risk_level": "low",
      "allowed_actions": ["read"],
      "external": false,
      "network": false,
      "write_back": false,
      "disabled": false
    },
    {
      "tool_ref": "tool://local_metric_compute@0.1.0",
      "tool_id": "local_metric_compute",
      "policy_version": "0.1.0",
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

`configs/developer_sandbox/promotion_approvals.json`:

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

`configs/developer_sandbox/metrics_config.json`:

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

- [ ] **Step 1.2: Write config validation tests**

`tests/test_developer_sandbox_config.py` must include:

```python
import copy
import unittest
from pathlib import Path

from powerbanana.sandbox_config import (
    REQUIRED_ACTOR_IDS,
    REQUIRED_CONFIG_FILES,
    load_developer_sandbox_config,
    validate_developer_sandbox_config,
)


CONFIG_DIR = Path("configs/developer_sandbox")


class DeveloperSandboxConfigTests(unittest.TestCase):
    def test_loads_required_sandbox_config_files(self):
        config = load_developer_sandbox_config(CONFIG_DIR)
        self.assertEqual(set(config), {name.removesuffix(".json") for name in REQUIRED_CONFIG_FILES})
        self.assertEqual(validate_developer_sandbox_config(config), [])

    def test_rejects_missing_tenant_id(self):
        config = load_developer_sandbox_config(CONFIG_DIR)
        config["tenant"].pop("tenant_id")
        findings = validate_developer_sandbox_config(config)
        self.assertIn("tenant_id_required", [finding["check_id"] for finding in findings])

    def test_requires_tenant_sandbox_profile(self):
        config = load_developer_sandbox_config(CONFIG_DIR)
        config["tenant"]["deployment_profile"] = "pilot_tenant"
        findings = validate_developer_sandbox_config(config)
        self.assertIn("deployment_profile_developer_sandbox", [finding["check_id"] for finding in findings])

    def test_requires_all_fixed_actor_fixtures(self):
        config = load_developer_sandbox_config(CONFIG_DIR)
        config["actors"]["actors"] = [actor for actor in config["actors"]["actors"] if actor["actor_id"] != "auditor"]
        findings = validate_developer_sandbox_config(config)
        self.assertIn("required_actors_present", [finding["check_id"] for finding in findings])
        self.assertEqual(set(REQUIRED_ACTOR_IDS), {
            "business_user",
            "scenario_owner",
            "business_owner",
            "technical_owner",
            "governance_reviewer",
            "runtime_operator",
            "auditor",
            "developer",
            "platform_admin",
        })

    def test_requires_reference_scenario_not_production_selectable(self):
        config = load_developer_sandbox_config(CONFIG_DIR)
        config["scenario_states"]["scenarios"][0]["production_selectable"] = True
        findings = validate_developer_sandbox_config(config)
        self.assertIn("reference_scenario_not_production_selectable", [finding["check_id"] for finding in findings])

    def test_requires_tool_policies_read_compute_only(self):
        config = load_developer_sandbox_config(CONFIG_DIR)
        config["tool_policies"]["tools"][0]["network"] = True
        findings = validate_developer_sandbox_config(config)
        self.assertIn("tool_policies_local_only", [finding["check_id"] for finding in findings])

    def test_requires_raw_evidence_default_redacted(self):
        config = load_developer_sandbox_config(CONFIG_DIR)
        config["tenant"]["raw_evidence_default"] = "full"
        findings = validate_developer_sandbox_config(config)
        self.assertIn("raw_evidence_default_redacted", [finding["check_id"] for finding in findings])
```

- [ ] **Step 1.3: Implement config loader**

`powerbanana/sandbox_config.py` must implement:

```python
REQUIRED_CONFIG_FILES = (
    "tenant.json",
    "actors.json",
    "policies.json",
    "scenario_states.json",
    "tool_policies.json",
    "promotion_approvals.json",
    "metrics_config.json",
)

REQUIRED_ACTOR_IDS = (
    "business_user",
    "scenario_owner",
    "business_owner",
    "technical_owner",
    "governance_reviewer",
    "runtime_operator",
    "auditor",
    "developer",
    "platform_admin",
)

load_developer_sandbox_config(config_dir: Path) -> dict
validate_developer_sandbox_config(config: dict) -> list[dict]
```

Implementation requirements:

- Load files with `json.loads(path.read_text(encoding="utf-8"))`.
- Return config keys without `.json`.
- Missing files produce a synthetic section value of `{}` and a validation finding from `validate_developer_sandbox_config()`.
- Validation finding shape is `{"check_id": str, "status": "failed", "message": str}`.
- Return findings in deterministic order matching these check ids: `required_config_files_present`, `tenant_id_required`, `tenant_id_tenant_sandbox`, `deployment_profile_developer_sandbox`, `external_integrations_mock_only`, `raw_evidence_default_redacted`, `required_actors_present`, `actors_active_tenant_sandbox`, `default_decision_deny`, `raw_evidence_roles_limited`, `operator_roles_present`, `promotion_roles_present`, `reference_scenario_not_production_selectable`, `tool_policies_local_only`, `promotion_notifications_record_only`, `metrics_summary_groups_present`.

- [ ] **Step 1.4: Verify Task 1**

Run:

```powershell
python -m unittest tests.test_developer_sandbox_config -v
python -m unittest discover -s tests
```

Expected: PASS.

## Task 2: Actor Registry

**Files:**
- Create: `powerbanana/actor_registry.py`
- Test: `tests/test_actor_registry.py`

**Interfaces:**
- Consumes: `load_developer_sandbox_config(config_dir: Path) -> dict`
- Produces: `get_actor(actor_ref: str, *, config_dir: Path = Path("configs/developer_sandbox")) -> dict`
- Produces: `actor_has_role(actor_ref: str, role: str, *, config_dir: Path = Path("configs/developer_sandbox")) -> bool`
- Produces: `require_actor_role(actor_ref: str, role: str, *, config_dir: Path = Path("configs/developer_sandbox")) -> None`
- Produces: `list_actors(role: str | None = None, *, config_dir: Path = Path("configs/developer_sandbox")) -> list[dict]`

- [ ] **Step 2.1: Write actor registry tests**

`tests/test_actor_registry.py` must include:

```python
import unittest
from pathlib import Path

from powerbanana.actor_registry import actor_has_role, get_actor, list_actors, require_actor_role
from powerbanana.runtime_contracts import PermissionPolicyError


CONFIG_DIR = Path("configs/developer_sandbox")


class ActorRegistryTests(unittest.TestCase):
    def test_get_actor_by_ref(self):
        actor = get_actor("actor://tenant_sandbox/auditor", config_dir=CONFIG_DIR)
        self.assertEqual(actor["actor_id"], "auditor")
        self.assertIn("auditor", actor["roles"])

    def test_list_actors_by_role(self):
        actors = list_actors("runtime_operator", config_dir=CONFIG_DIR)
        self.assertEqual({actor["actor_id"] for actor in actors}, {"runtime_operator", "platform_admin"})

    def test_require_actor_role_passes(self):
        require_actor_role("actor://tenant_sandbox/platform_admin", "runtime_operator", config_dir=CONFIG_DIR)
        self.assertTrue(actor_has_role("actor://tenant_sandbox/platform_admin", "platform_admin", config_dir=CONFIG_DIR))

    def test_require_actor_role_fails(self):
        with self.assertRaises(PermissionPolicyError):
            require_actor_role("actor://tenant_sandbox/business_user", "auditor", config_dir=CONFIG_DIR)

    def test_unknown_actor_fails_closed(self):
        with self.assertRaises(PermissionPolicyError):
            get_actor("actor://tenant_sandbox/missing_actor", config_dir=CONFIG_DIR)
```

- [ ] **Step 2.2: Implement actor registry**

Implementation requirements:

- Load actors through `sandbox_config.py`.
- Unknown actor raises `PermissionPolicyError("unknown actor: <actor_ref>")`.
- Inactive or wrong-tenant actor raises `PermissionPolicyError`.
- `list_actors(role=None)` returns active actors in config order.
- `list_actors(role="...")` filters actors whose `roles` include the role.
- `require_actor_role()` raises `PermissionPolicyError("actor lacks role: <role>")` when role is absent.
- Do not add actor create, disable, or role-edit functions.

- [ ] **Step 2.3: Verify Task 2**

Run:

```powershell
python -m unittest tests.test_actor_registry -v
python -m unittest discover -s tests
```

Expected: PASS.

## Task 3: Policy Engine And Sandbox Record Plumbing

**Files:**
- Create: `powerbanana/policy_engine.py`
- Modify: `powerbanana/event_store.py`
- Test: `tests/test_policy_engine.py`

**Interfaces:**
- Consumes: actor registry APIs from Task 2.
- Produces: `evaluate_policy(request: dict, *, config_dir: Path = Path("configs/developer_sandbox")) -> dict`
- Produces: `record_policy_decision(store: EventStore, decision: dict) -> str`
- Produces: `EventStore.append_record(record: dict) -> dict`

- [ ] **Step 3.1: Write policy engine tests**

`tests/test_policy_engine.py` must include:

```python
import unittest
from pathlib import Path

from powerbanana.event_store import EventStore
from powerbanana.policy_engine import evaluate_policy, record_policy_decision


CONFIG_DIR = Path("configs/developer_sandbox")


def request(actor_ref, action, resource_ref):
    return {
        "tenant_id": "tenant_sandbox",
        "actor_ref": actor_ref,
        "action": action,
        "resource_ref": resource_ref,
        "policy_ref": f"policy://developer_sandbox/{action.replace('.', '_')}",
        "evidence_refs": [],
        "context": {},
    }


class PolicyEngineTests(unittest.TestCase):
    def test_policy_decision_has_required_fields(self):
        decision = evaluate_policy(
            request("actor://tenant_sandbox/business_user", "tool.read", "tool://local_csv_reader@0.1.0"),
            config_dir=CONFIG_DIR,
        )
        self.assertEqual(set(decision).issuperset({
            "record_family",
            "record_type",
            "record_id",
            "decision_id",
            "tenant_id",
            "actor_ref",
            "action",
            "resource_ref",
            "policy_ref",
            "decision",
            "reason_code",
            "evidence_refs",
            "created_at",
        }), True)

    def test_allow_tool_read_for_allowed_role(self):
        decision = evaluate_policy(
            request("actor://tenant_sandbox/business_user", "tool.read", "tool://local_csv_reader@0.1.0"),
            config_dir=CONFIG_DIR,
        )
        self.assertEqual(decision["decision"], "allow")
        self.assertEqual(decision["reason_code"], "tool_role_allowed")

    def test_deny_raw_evidence_for_business_user(self):
        decision = evaluate_policy(
            request("actor://tenant_sandbox/business_user", "raw_evidence.access", "artifact://banana_bunch_001/source_snapshot/1"),
            config_dir=CONFIG_DIR,
        )
        self.assertEqual(decision["decision"], "deny")
        self.assertEqual(decision["reason_code"], "raw_evidence_role_denied")

    def test_allow_redacted_raw_evidence_for_auditor(self):
        decision = evaluate_policy(
            request("actor://tenant_sandbox/auditor", "raw_evidence.access", "artifact://banana_bunch_001/source_snapshot/1"),
            config_dir=CONFIG_DIR,
        )
        self.assertEqual(decision["decision"], "allow")
        self.assertEqual(decision["reason_code"], "raw_evidence_redacted_allowed")

    def test_deny_operator_action_for_non_operator(self):
        decision = evaluate_policy(
            request("actor://tenant_sandbox/business_user", "operator.apply", "scenario://sales_channel_analysis@0.1.0"),
            config_dir=CONFIG_DIR,
        )
        self.assertEqual(decision["decision"], "deny")
        self.assertEqual(decision["reason_code"], "operator_role_denied")

    def test_policy_decision_can_be_recorded(self):
        store = EventStore()
        decision = evaluate_policy(
            request("actor://tenant_sandbox/business_user", "tool.read", "tool://local_csv_reader@0.1.0"),
            config_dir=CONFIG_DIR,
        )
        ref = record_policy_decision(store, decision)
        self.assertEqual(ref, "policy-decision://policy_decision_001")
        self.assertEqual(store.all_records()[0]["record_family"], "policy_decision")
```

- [ ] **Step 3.2: Extend EventStore for sandbox records**

Modify `powerbanana/event_store.py`:

- Add these fields to `RECORD_ID_FIELDS`: `decision_id`, `approval_task_id`, `notification_task_id`, `operator_action_id`, `raw_evidence_access_id`, `metric_id`, `readiness_report_id`, `error_artifact_id`.
- Add public method `append_record(self, record: dict) -> dict` that calls `self._accept(record, write=True)`.
- Keep existing append methods unchanged.
- Existing tests must still pass.

- [ ] **Step 3.3: Implement policy engine**

`powerbanana/policy_engine.py` implementation requirements:

- `evaluate_policy()` returns a record with `record_family: "policy_decision"` and `record_type: "policy_decision"`.
- Deterministic ids may start with `policy_decision_001`; tests only require the first call in a fresh process to use that id.
- Allowed decisions are `allow`, `deny`, `require_human_gate`, and `require_operator_action`.
- Supported actions:
  - `scenario.bind`: allow when the reference scenario is sandbox-enabled, not disabled, and not production-selectable.
  - `tool.read`: allow for configured tool roles when tool action includes `read`, tool is not disabled, and tool is local-only.
  - `tool.compute`: allow for configured tool roles when tool action includes `compute`, tool is not disabled, and tool is local-only.
  - `raw_evidence.access`: allow only for `auditor` or `governance_reviewer`.
  - `operator.apply`: allow only for `runtime_operator` or `platform_admin`.
  - `approval_task.act`: allow for `business_owner` or `technical_owner`.
  - `audit_export.request`: require `runtime_operator`, `platform_admin`, or `auditor`.
  - `replay.request`: require `runtime_operator` or `platform_admin`.
- Unknown actor, unknown action, unknown tool ref, disabled scenario, disabled tool, or missing policy config returns `decision: "deny"` with a specific `reason_code`.
- `record_policy_decision()` appends the record through `EventStore.append_record()` and returns `policy-decision://<decision_id>`.

- [ ] **Step 3.4: Verify Task 3**

Run:

```powershell
python -m unittest tests.test_policy_engine -v
python -m unittest discover -s tests
```

Expected: PASS.

## Task 4: Operator Controls

**Files:**
- Create: `powerbanana/operator_controls.py`
- Test: `tests/test_operator_controls.py`

**Interfaces:**
- Consumes: `evaluate_policy()`, `record_policy_decision()`, `EventStore.append_record()`.
- Produces: `create_operator_action(request: dict) -> dict`
- Produces: `apply_operator_action(store: EventStore, request: dict, *, config_dir: Path = Path("configs/developer_sandbox")) -> dict`

- [ ] **Step 4.1: Write operator controls tests**

`tests/test_operator_controls.py` must include:

```python
import unittest
from pathlib import Path

from powerbanana.event_store import EventStore
from powerbanana.operator_controls import apply_operator_action, create_operator_action
from powerbanana.runtime_contracts import PermissionPolicyError


CONFIG_DIR = Path("configs/developer_sandbox")


def request(action, actor_ref="actor://tenant_sandbox/runtime_operator", target_ref="scenario://sales_channel_analysis@0.1.0"):
    return {
        "tenant_id": "tenant_sandbox",
        "actor_ref": actor_ref,
        "action": action,
        "target_ref": target_ref,
        "reason": "sandbox_policy_test",
    }


class OperatorControlsTests(unittest.TestCase):
    def test_disable_scenario_creates_enforced_operator_action(self):
        store = EventStore()
        result = apply_operator_action(store, request("disable_scenario"), config_dir=CONFIG_DIR)
        self.assertEqual(result["operator_action"]["effect_mode"], "enforced")
        self.assertEqual(result["operator_action"]["status"], "applied")

    def test_disable_tool_policy_creates_enforced_operator_action(self):
        store = EventStore()
        result = apply_operator_action(
            store,
            request("disable_tool_policy", target_ref="tool://local_csv_reader@0.1.0"),
            config_dir=CONFIG_DIR,
        )
        self.assertEqual(result["operator_action"]["effect_mode"], "enforced")

    def test_quarantine_bunch_creates_enforced_operator_action(self):
        store = EventStore()
        result = apply_operator_action(store, request("quarantine_bunch", target_ref="bunch://banana_bunch_001"), config_dir=CONFIG_DIR)
        self.assertEqual(result["operator_action"]["effect_mode"], "enforced")

    def test_pause_resume_replay_audit_export_are_record_only(self):
        for action in ("pause_bunch", "resume_bunch", "request_replay", "request_audit_export"):
            store = EventStore()
            result = apply_operator_action(store, request(action, target_ref="bunch://banana_bunch_001"), config_dir=CONFIG_DIR)
            self.assertEqual(result["operator_action"]["effect_mode"], "record_only")

    def test_non_operator_cannot_apply_operator_action(self):
        with self.assertRaises(PermissionPolicyError):
            apply_operator_action(EventStore(), request("disable_scenario", actor_ref="actor://tenant_sandbox/business_user"), config_dir=CONFIG_DIR)

    def test_create_operator_action_has_required_fields(self):
        action = create_operator_action({
            "tenant_id": "tenant_sandbox",
            "actor_ref": "actor://tenant_sandbox/runtime_operator",
            "action": "disable_tool_policy",
            "target_ref": "tool://local_csv_reader@0.1.0",
            "policy_decision_ref": "policy-decision://policy_decision_001",
            "reason": "sandbox_policy_test",
        })
        self.assertEqual(action["record_family"], "operator_action")
        self.assertEqual(action["effect_mode"], "enforced")
```

- [ ] **Step 4.2: Implement operator controls**

Implementation requirements:

- Allowed actions: `disable_scenario`, `disable_tool_policy`, `quarantine_bunch`, `pause_bunch`, `resume_bunch`, `request_replay`, `request_audit_export`.
- `disable_scenario`, `disable_tool_policy`, and `quarantine_bunch` use `effect_mode: "enforced"`.
- The other allowed actions use `effect_mode: "record_only"`.
- `apply_operator_action()` first records a policy decision.
- If the policy decision is not `allow`, raise `PermissionPolicyError`.
- Every successful call appends the policy decision and the operator action.
- Operator action shape includes `record_family`, `record_type`, `record_id`, `operator_action_id`, `tenant_id`, `actor_ref`, `action`, `target_ref`, `policy_decision_ref`, `effect_mode`, `reason`, `status`, and `created_at`.
- Operator controls must not modify historical runtime events, artifacts, evaluations, checkpoints, final reports, or audit records.

- [ ] **Step 4.3: Verify Task 4**

Run:

```powershell
python -m unittest tests.test_operator_controls -v
python -m unittest discover -s tests
```

Expected: PASS.

## Task 5: Raw Evidence Access

**Files:**
- Create: `powerbanana/raw_evidence.py`
- Test: `tests/test_raw_evidence_access.py`

**Interfaces:**
- Consumes: `evaluate_policy()`, `record_policy_decision()`, `EventStore.append_record()`.
- Produces: `request_raw_evidence_access(store: EventStore, request: dict, *, config_dir: Path = Path("configs/developer_sandbox")) -> dict`
- Produces: `render_raw_evidence_payload(record: dict) -> dict`

- [ ] **Step 5.1: Write raw evidence tests**

`tests/test_raw_evidence_access.py` must include:

```python
import unittest
from pathlib import Path

from powerbanana.event_store import EventStore
from powerbanana.raw_evidence import render_raw_evidence_payload, request_raw_evidence_access
from powerbanana.runtime_contracts import PermissionPolicyError


CONFIG_DIR = Path("configs/developer_sandbox")


def access_request(actor_ref):
    return {
        "tenant_id": "tenant_sandbox",
        "actor_ref": actor_ref,
        "purpose": "verify_audit_chain",
        "banana_bunch_ref": "bunch://banana_bunch_001",
        "evidence_ref": "artifact://banana_bunch_001/source_snapshot/1",
    }


class RawEvidenceAccessTests(unittest.TestCase):
    def test_auditor_request_creates_raw_evidence_access_record(self):
        result = request_raw_evidence_access(EventStore(), access_request("actor://tenant_sandbox/auditor"), config_dir=CONFIG_DIR)
        self.assertEqual(result["raw_evidence_access"]["record_family"], "raw_evidence_access")
        self.assertEqual(result["raw_evidence_access"]["access_mode"], "redacted")

    def test_governance_reviewer_request_creates_raw_evidence_access_record(self):
        result = request_raw_evidence_access(EventStore(), access_request("actor://tenant_sandbox/governance_reviewer"), config_dir=CONFIG_DIR)
        self.assertEqual(result["raw_evidence_access"]["access_mode"], "redacted")

    def test_business_user_request_denied(self):
        with self.assertRaises(PermissionPolicyError):
            request_raw_evidence_access(EventStore(), access_request("actor://tenant_sandbox/business_user"), config_dir=CONFIG_DIR)

    def test_default_payload_is_redacted(self):
        result = request_raw_evidence_access(EventStore(), access_request("actor://tenant_sandbox/auditor"), config_dir=CONFIG_DIR)
        payload = render_raw_evidence_payload(result["raw_evidence_access"])
        self.assertEqual(payload["access_mode"], "redacted")
        self.assertNotIn("raw_rows", payload)
        self.assertEqual(payload["redaction"], "raw_payload_omitted")

    def test_audit_record_ref_is_linked(self):
        result = request_raw_evidence_access(EventStore(), access_request("actor://tenant_sandbox/auditor"), config_dir=CONFIG_DIR)
        self.assertTrue(result["raw_evidence_access"]["audit_record_ref"].startswith("audit://banana_bunch_001/raw_evidence_access/"))
```

- [ ] **Step 5.2: Implement raw evidence access**

Implementation requirements:

- Request requires `actor_ref`, `purpose`, `banana_bunch_ref`, and `evidence_ref`.
- Missing `purpose` raises `PermissionPolicyError`.
- Every request evaluates and records a policy decision.
- Allowed requests append a `raw_evidence_access` record and an audit record.
- Denied requests append the policy decision and raise `PermissionPolicyError` without returning a payload.
- `render_raw_evidence_payload()` returns refs and redaction metadata only:

```python
{
    "access_mode": "redacted",
    "evidence_ref": "<evidence_ref>",
    "banana_bunch_ref": "<banana_bunch_ref>",
    "redaction": "raw_payload_omitted",
}
```

- Complete raw payload export is not part of Developer Sandbox.

- [ ] **Step 5.3: Verify Task 5**

Run:

```powershell
python -m unittest tests.test_raw_evidence_access -v
python -m unittest discover -s tests
```

Expected: PASS.

## Task 6: Sandbox Metrics

**Files:**
- Create: `powerbanana/sandbox_metrics.py`
- Test: `tests/test_sandbox_metrics.py`

**Interfaces:**
- Consumes: `EventStore.append_record()` and `EventStore.all_records()`.
- Produces: `record_metric(store: EventStore, metric: dict) -> str`
- Produces: `build_metrics_summary(store: EventStore) -> dict`

- [ ] **Step 6.1: Write sandbox metrics tests**

`tests/test_sandbox_metrics.py` must include:

```python
import unittest

from powerbanana.event_store import EventStore
from powerbanana.sandbox_metrics import build_metrics_summary, record_metric


def metric(metric_name, dimensions):
    return {
        "tenant_id": "tenant_sandbox",
        "metric_name": metric_name,
        "dimensions": dimensions,
        "value": 1,
        "source_ref": "bunch://banana_bunch_001",
    }


class SandboxMetricsTests(unittest.TestCase):
    def test_record_metric(self):
        store = EventStore()
        ref = record_metric(store, metric("bunch_outcome", {"outcome": "completed"}))
        self.assertEqual(ref, "sandbox-metric://sandbox_metric_001")
        self.assertEqual(store.all_records()[0]["record_family"], "sandbox_metric")

    def test_aggregate_bunch_outcome_counts(self):
        store = EventStore()
        record_metric(store, metric("bunch_outcome", {"outcome": "completed"}))
        summary = build_metrics_summary(store)
        self.assertEqual(summary["bunch_outcome_counts"], {"completed": 1})

    def test_aggregate_tool_denial_counts(self):
        store = EventStore()
        record_metric(store, metric("tool_policy_denial", {"tool_ref": "tool://local_csv_reader@0.1.0"}))
        summary = build_metrics_summary(store)
        self.assertEqual(summary["tool_policy_denial_counts"], {"tool://local_csv_reader@0.1.0": 1})

    def test_aggregate_raw_evidence_access_counts(self):
        store = EventStore()
        record_metric(store, metric("raw_evidence_access", {"access_mode": "redacted"}))
        summary = build_metrics_summary(store)
        self.assertEqual(summary["raw_evidence_access_counts"], {"redacted": 1})

    def test_aggregate_operator_action_counts(self):
        store = EventStore()
        record_metric(store, metric("operator_action", {"action": "disable_tool_policy"}))
        summary = build_metrics_summary(store)
        self.assertEqual(summary["operator_action_counts"], {"disable_tool_policy": 1})

    def test_metrics_summary_ignores_unknown_records(self):
        store = EventStore()
        store.append_record({
            "record_family": "unknown_sandbox_record",
            "record_type": "unknown_sandbox_record",
            "record_id": "unknown_001",
            "tenant_id": "tenant_sandbox",
            "actor_id": "actor://tenant_sandbox/system_component/test",
            "correlation_id": "corr_test",
            "causation_id": "manual",
            "visibility": "sandbox_private",
            "created_at": "2026-06-23T00:00:00Z",
        })
        summary = build_metrics_summary(store)
        self.assertEqual(summary["bunch_outcome_counts"], {})
```

- [ ] **Step 6.2: Implement metrics module**

Implementation requirements:

- Required metric names: `bunch_outcome`, `human_gate`, `tool_policy_denial`, `replay_mismatch`, `raw_evidence_access`, `operator_action`.
- `record_metric()` fills `record_family`, `record_type`, `record_id`, `metric_id`, `created_at`, and EventStore metadata fields needed by `validate_record()`.
- `record_metric()` appends through `EventStore.append_record()` and returns `sandbox-metric://<metric_id>`.
- `build_metrics_summary()` returns:

```python
{
    "bunch_outcome_counts": {},
    "human_gate_counts": {},
    "tool_policy_denial_counts": {},
    "replay_mismatch_counts": {},
    "raw_evidence_access_counts": {},
    "operator_action_counts": {},
}
```

- Count dimensions:
  - `bunch_outcome`: `dimensions["outcome"]`
  - `human_gate`: `dimensions["gate_action"]`
  - `tool_policy_denial`: `dimensions["tool_ref"]`
  - `replay_mismatch`: `dimensions["scenario_ref"]`
  - `raw_evidence_access`: `dimensions["access_mode"]`
  - `operator_action`: `dimensions["action"]`
- Unknown records do not crash summary generation.
- Do not add dashboard, alert, SLO burn-rate, or time-series backend behavior.

- [ ] **Step 6.3: Verify Task 6**

Run:

```powershell
python -m unittest tests.test_sandbox_metrics -v
python -m unittest discover -s tests
```

Expected: PASS.

## Task 7: Readiness And CLI

**Files:**
- Create: `powerbanana/sandbox_readiness.py`
- Modify: `powerbanana/cli.py`
- Test: `tests/test_sandbox_readiness.py`
- Test: `tests/test_sandbox_cli.py`

**Interfaces:**
- Consumes: config loader, actor registry, metrics summary.
- Produces: `run_developer_sandbox_readiness(config_dir: Path, repo_root: Path) -> dict`
- Produces CLI: `python -m powerbanana.cli check-sandbox --config configs\developer_sandbox`
- Produces CLI: `python -m powerbanana.cli metrics-summary --run-dir runs\banana_bunch_001`

- [ ] **Step 7.1: Write readiness tests**

`tests/test_sandbox_readiness.py` must include:

```python
import copy
import json
import shutil
import tempfile
import unittest
from pathlib import Path

from powerbanana.sandbox_readiness import run_developer_sandbox_readiness


CONFIG_DIR = Path("configs/developer_sandbox")
REPO_ROOT = Path(".")


def copy_config_dir():
    temp_root = Path(tempfile.mkdtemp())
    target = temp_root / "developer_sandbox"
    shutil.copytree(CONFIG_DIR, target)
    return temp_root, target


class SandboxReadinessTests(unittest.TestCase):
    def test_readiness_passes_with_default_config(self):
        report = run_developer_sandbox_readiness(CONFIG_DIR, REPO_ROOT)
        self.assertEqual(report["record_family"], "sandbox_readiness_report")
        self.assertEqual(report["status"], "passed")

    def test_readiness_fails_when_required_actor_missing(self):
        temp_root, temp_config = copy_config_dir()
        try:
            path = temp_config / "actors.json"
            data = json.loads(path.read_text(encoding="utf-8"))
            data["actors"] = [actor for actor in data["actors"] if actor["actor_id"] != "auditor"]
            path.write_text(json.dumps(data), encoding="utf-8")
            report = run_developer_sandbox_readiness(temp_config, REPO_ROOT)
            self.assertEqual(report["status"], "failed")
            self.assertIn("required_actors_present", [check["check_id"] for check in report["checks"]])
        finally:
            shutil.rmtree(temp_root)

    def test_readiness_fails_when_reference_scenario_is_production_selectable(self):
        temp_root, temp_config = copy_config_dir()
        try:
            path = temp_config / "scenario_states.json"
            data = json.loads(path.read_text(encoding="utf-8"))
            data["scenarios"][0]["production_selectable"] = True
            path.write_text(json.dumps(data), encoding="utf-8")
            report = run_developer_sandbox_readiness(temp_config, REPO_ROOT)
            self.assertEqual(report["status"], "failed")
            self.assertIn("reference_scenario_not_production_selectable", [check["check_id"] for check in report["checks"]])
        finally:
            shutil.rmtree(temp_root)
```

- [ ] **Step 7.2: Write CLI smoke tests**

`tests/test_sandbox_cli.py` must include:

```python
import subprocess
import sys
import unittest


class SandboxCliTests(unittest.TestCase):
    def test_check_sandbox_command_passes_with_default_config(self):
        completed = subprocess.run(
            [sys.executable, "-m", "powerbanana.cli", "check-sandbox", "--config", "configs/developer_sandbox"],
            check=True,
            capture_output=True,
            text=True,
        )
        self.assertIn("sandbox_status=passed", completed.stdout)

    def test_check_sandbox_command_fails_when_required_config_missing(self):
        completed = subprocess.run(
            [sys.executable, "-m", "powerbanana.cli", "check-sandbox", "--config", "configs/missing_sandbox"],
            check=False,
            capture_output=True,
            text=True,
        )
        self.assertNotEqual(completed.returncode, 0)
        self.assertIn("sandbox_status=failed", completed.stdout)

    def test_metrics_summary_command_outputs_required_counts(self):
        subprocess.run(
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
        completed = subprocess.run(
            [sys.executable, "-m", "powerbanana.cli", "metrics-summary", "--run-dir", "runs/banana_bunch_001"],
            check=True,
            capture_output=True,
            text=True,
        )
        self.assertIn("bunch_outcome_counts", completed.stdout)
        self.assertIn("operator_action_counts", completed.stdout)
```

- [ ] **Step 7.3: Implement readiness module**

Implementation requirements:

- Read config and convert validation findings into readiness checks.
- Include checks for config files, required actors, required policies, scenario sandbox state, `production_selectable: false`, local-only tool policies, raw evidence default redacted, required test files, and failure sequence test file.
- Missing tests should fail readiness once this task is complete, except `tests/test_developer_sandbox_failure_sequences.py` may be reported as warning until Task 8 is finished. Task 9 makes it required.
- Report shape:

```python
{
    "record_family": "sandbox_readiness_report",
    "record_type": "sandbox_readiness_report",
    "record_id": "sandbox_readiness_report_001",
    "readiness_report_id": "sandbox_readiness_report_001",
    "tenant_id": "tenant_sandbox",
    "deployment_profile": "developer_sandbox",
    "status": "passed",
    "checks": [{"check_id": "required_actors_present", "status": "passed", "details": {}}],
    "created_at": "2026-06-23T00:00:00Z",
}
```

- [ ] **Step 7.4: Extend CLI**

Modify `powerbanana/cli.py`:

- Keep existing `run-reference` command and output unchanged for successful reference runs.
- Add `check-sandbox --config <path>`.
- `check-sandbox` prints:

```text
sandbox_status=passed
check=required_configs_present passed
check=required_actors_present passed
```

- Return exit code `0` only when report status is `passed`.
- Add `metrics-summary --run-dir <path>`.
- `metrics-summary` reads `<run-dir>/event_store.jsonl` through `EventStore(jsonl_path)` and prints `json.dumps(summary, sort_keys=True)`.

- [ ] **Step 7.5: Verify Task 7**

Run:

```powershell
python -m unittest tests.test_sandbox_readiness tests.test_sandbox_cli -v
python -m powerbanana.cli check-sandbox --config configs\developer_sandbox
python -m powerbanana.cli metrics-summary --run-dir runs\banana_bunch_001
python -m unittest discover -s tests
```

Expected: PASS, `sandbox_status=passed`, and metrics JSON includes `bunch_outcome_counts`.

## Task 8: Governed Failure Sequence E2E Tests

**Files:**
- Modify: `powerbanana/single_bunch_runtime.py`
- Create or modify helper module if useful: `powerbanana/sandbox_failure_sequences.py`
- Test: `tests/test_developer_sandbox_failure_sequences.py`

**Interfaces:**
- Consumes: config, policy engine, human gates, recovery, audit, checkpoints, metrics.
- Modifies: `run_reference_bunch(*, dataset_path: Path, question: str, run_root: Path, banana_bunch_id: str | None = None, sandbox_config_dir: Path | None = None) -> dict`
- Existing calls without `sandbox_config_dir` must remain valid.

- [ ] **Step 8.1: Write failure sequence tests**

`tests/test_developer_sandbox_failure_sequences.py` must include:

```python
import csv
import json
import shutil
import tempfile
import unittest
from pathlib import Path

from powerbanana.single_bunch_runtime import run_reference_bunch


CONFIG_DIR = Path("configs/developer_sandbox")


class DeveloperSandboxFailureSequenceTests(unittest.TestCase):
    def setUp(self):
        self.temp_root = Path(tempfile.mkdtemp())
        self.run_root = self.temp_root / "runs"

    def tearDown(self):
        shutil.rmtree(self.temp_root)

    def records(self, bunch_id):
        path = self.run_root / bunch_id / "event_store.jsonl"
        return [json.loads(line) for line in path.read_text(encoding="utf-8").splitlines() if line.strip()]

    def write_csv(self, name, rows, fieldnames=("channel", "revenue")):
        path = self.temp_root / name
        with path.open("w", encoding="utf-8", newline="") as handle:
            writer = csv.DictWriter(handle, fieldnames=fieldnames)
            writer.writeheader()
            for row in rows:
                writer.writerow(row)
        return path

    def assert_common_failure_records(self, result, records):
        self.assertNotEqual(result["lifecycle_state"], "completed")
        families = {record["record_family"] for record in records}
        self.assertIn("runtime_event", families)
        self.assertIn("evaluation_aggregate", families)
        self.assertIn("banana_bunch_checkpoint", families)
        self.assertIn("audit_record", families)
        self.assertIn("sandbox_metric", families)
        self.assertNotIn("final_answer", result)

    def test_unsupported_question_creates_needs_clarification_sequence(self):
        result = run_reference_bunch(
            dataset_path=Path("samples/sales_channels.csv"),
            question="What should our marketing strategy be?",
            run_root=self.run_root,
            banana_bunch_id="banana_bunch_failure_001",
            sandbox_config_dir=CONFIG_DIR,
        )
        records = self.records("banana_bunch_failure_001")
        self.assert_common_failure_records(result, records)
        self.assertEqual(result["strongest_gate_action"], "needs_clarification")
        self.assertEqual(result["lifecycle_state"], "waiting_for_human")
        self.assertIn("human_gate_ref", result)

    def test_missing_file_creates_governed_failure_sequence(self):
        result = run_reference_bunch(
            dataset_path=self.temp_root / "missing.csv",
            question="Which channel has the highest revenue?",
            run_root=self.run_root,
            banana_bunch_id="banana_bunch_failure_002",
            sandbox_config_dir=CONFIG_DIR,
        )
        records = self.records("banana_bunch_failure_002")
        self.assert_common_failure_records(result, records)
        self.assertEqual(result["lifecycle_state"], "blocked")
        self.assertFalse(any(record.get("payload", {}).get("artifact_type") == "input_snapshot_artifact" for record in records))

    def test_empty_file_creates_governed_failure_sequence(self):
        path = self.temp_root / "empty.csv"
        path.write_text("", encoding="utf-8")
        result = run_reference_bunch(
            dataset_path=path,
            question="Which channel has the highest revenue?",
            run_root=self.run_root,
            banana_bunch_id="banana_bunch_failure_003",
            sandbox_config_dir=CONFIG_DIR,
        )
        records = self.records("banana_bunch_failure_003")
        self.assert_common_failure_records(result, records)
        self.assertEqual(result["lifecycle_state"], "blocked")

    def test_missing_column_creates_clarification_sequence(self):
        path = self.write_csv("missing_column.csv", [{"channel": "email", "orders": "10"}], fieldnames=("channel", "orders"))
        result = run_reference_bunch(
            dataset_path=path,
            question="Which channel has the highest revenue?",
            run_root=self.run_root,
            banana_bunch_id="banana_bunch_failure_004",
            sandbox_config_dir=CONFIG_DIR,
        )
        records = self.records("banana_bunch_failure_004")
        self.assert_common_failure_records(result, records)
        self.assertEqual(result["strongest_gate_action"], "needs_clarification")
        self.assertEqual(result["lifecycle_state"], "waiting_for_human")

    def test_non_numeric_revenue_creates_clarification_sequence(self):
        path = self.write_csv("non_numeric.csv", [{"channel": "email", "revenue": "abc"}])
        result = run_reference_bunch(
            dataset_path=path,
            question="Which channel has the highest revenue?",
            run_root=self.run_root,
            banana_bunch_id="banana_bunch_failure_005",
            sandbox_config_dir=CONFIG_DIR,
        )
        records = self.records("banana_bunch_failure_005")
        self.assert_common_failure_records(result, records)
        self.assertEqual(result["strongest_gate_action"], "needs_clarification")
        self.assertEqual(result["lifecycle_state"], "waiting_for_human")

    def test_tool_policy_denied_creates_blocked_sequence(self):
        sandbox_root = self.temp_root / "developer_sandbox"
        shutil.copytree(CONFIG_DIR, sandbox_root)
        tool_policy_path = sandbox_root / "tool_policies.json"
        data = json.loads(tool_policy_path.read_text(encoding="utf-8"))
        data["tools"][0]["disabled"] = True
        tool_policy_path.write_text(json.dumps(data), encoding="utf-8")

        result = run_reference_bunch(
            dataset_path=Path("samples/sales_channels.csv"),
            question="Which channel has the highest revenue?",
            run_root=self.run_root,
            banana_bunch_id="banana_bunch_failure_006",
            sandbox_config_dir=sandbox_root,
        )
        records = self.records("banana_bunch_failure_006")
        self.assert_common_failure_records(result, records)
        self.assertEqual(result["lifecycle_state"], "blocked")
        self.assertFalse(any(record.get("payload", {}).get("artifact_type") == "input_snapshot_artifact" for record in records))
```

- [ ] **Step 8.2: Implement governed failure closure**

Implementation requirements:

- Add optional parameter `sandbox_config_dir: Path | None = None` to `run_reference_bunch()`; existing calls keep the same behavior for the successful sample path.
- When `sandbox_config_dir` is present, evaluate scenario binding and tool policy before tool execution.
- Classify supported questions deterministically. Supported questions are the existing highest-revenue-by-channel family:
  - contains `highest revenue`, or
  - contains `top revenue`, or
  - contains both `revenue` and `channel`.
- Unsupported but narrowable question:
  - write `bunch.created`, scenario binding attempt, planner evaluation, human gate record, evaluation aggregate with `needs_clarification`, checkpoint to `waiting_for_human`, audit record, `sandbox_metric` for `human_gate`;
  - return `lifecycle_state: "waiting_for_human"`, `strongest_gate_action: "needs_clarification"`, `human_gate_ref`, no `final_answer`.
- Missing file or empty file:
  - do not create input snapshot or metric artifact;
  - write error artifact entry, recovery decision entry, evaluation aggregate, checkpoint to `blocked`, audit record, `sandbox_metric` for `bunch_outcome`;
  - return `lifecycle_state: "blocked"`, no `final_answer`.
- Missing `revenue` or `channel`, and non-numeric revenue:
  - create an input validation failure record;
  - open a human gate with `needs_clarification`;
  - checkpoint to `waiting_for_human`;
  - return no `final_answer`.
- Disabled or denied tool:
  - record `policy_decision(decision="deny")` before tool execution;
  - do not call ToolGateway for that tool;
  - do not produce a tool output artifact;
  - checkpoint to `blocked`.
- Every failure path writes `event_store.jsonl` and derived `replay_manifest.json`/`replay_result.json` when enough records exist to compare durable state. Failure paths do not write a normal `final_report.json`; they may write `failure_report.json`.
- Failure records must use existing EventStore helpers where possible and `EventStore.append_record()` for sandbox-specific families.

- [ ] **Step 8.3: Verify Task 8**

Run:

```powershell
python -m unittest tests.test_developer_sandbox_failure_sequences -v
python -m unittest discover -s tests
```

Expected: PASS and no failure path prints or returns a false completed revenue answer.

## Task 9: Final Regression And Search Guards

**Files:**
- Modify: `docs/numbered-reference/01-document-index.md` if document summaries changed.
- Modify: `docs/numbered-reference/11-agent-ready-project-build-plan.md` only if it needs a pointer to the upgraded Developer Sandbox plan.
- Modify: `docs/powerbanana-current-design.md` only if entry criteria or status text changed.

**Interfaces:**
- Consumes: all tasks above.
- Produces: final Developer Sandbox readiness evidence.

- [ ] **Step 9.1: Run full tests**

Run:

```powershell
python -m unittest discover -s tests
```

Expected: PASS.

- [ ] **Step 9.2: Run happy-path CLI**

Run:

```powershell
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected:

```text
lifecycle_state=completed
final_report_ref=artifact://banana_bunch_001/final_report/1
final_answer=Email has the highest revenue at 1500.
```

- [ ] **Step 9.3: Run sandbox readiness CLI**

Run:

```powershell
python -m powerbanana.cli check-sandbox --config configs\developer_sandbox
```

Expected:

```text
sandbox_status=passed
```

- [ ] **Step 9.4: Run metrics summary CLI**

Run:

```powershell
python -m powerbanana.cli metrics-summary --run-dir runs\banana_bunch_001
```

Expected: valid JSON with keys `bunch_outcome_counts`, `human_gate_counts`, `tool_policy_denial_counts`, `replay_mismatch_counts`, `raw_evidence_access_counts`, and `operator_action_counts`.

- [ ] **Step 9.5: Run forbidden capability search guard**

Run:

```powershell
rg -n "SMTP|Slack|Feishu|Teams|SSO|LDAP|OAuth|requests\.|urllib|socket|database|network tools|production_selectable.*true|planner_selectable.*True" powerbanana tests configs docs -S
```

Expected: matches are allowed only in negative tests, explicit forbidden-capability text, or config assertions that production selection stays false.

- [ ] **Step 9.6: Confirm required files exist**

Run:

```powershell
python -c "from pathlib import Path; required=['configs/developer_sandbox/tenant.json','configs/developer_sandbox/actors.json','configs/developer_sandbox/policies.json','configs/developer_sandbox/scenario_states.json','configs/developer_sandbox/tool_policies.json','configs/developer_sandbox/promotion_approvals.json','configs/developer_sandbox/metrics_config.json','powerbanana/sandbox_config.py','powerbanana/actor_registry.py','powerbanana/policy_engine.py','powerbanana/operator_controls.py','powerbanana/raw_evidence.py','powerbanana/sandbox_metrics.py','powerbanana/sandbox_readiness.py','tests/test_developer_sandbox_config.py','tests/test_actor_registry.py','tests/test_policy_engine.py','tests/test_operator_controls.py','tests/test_raw_evidence_access.py','tests/test_sandbox_metrics.py','tests/test_sandbox_readiness.py','tests/test_sandbox_cli.py','tests/test_developer_sandbox_failure_sequences.py']; missing=[path for path in required if not Path(path).exists()]; print('missing=' + ','.join(missing)); raise SystemExit(1 if missing else 0)"
```

Expected:

```text
missing=
```

## Acceptance Checklist

- [ ] Existing `local_reference` tests pass.
- [ ] Existing `run-reference` happy path still completes with the email answer.
- [ ] Sandbox configs exist and validate.
- [ ] Fixed actor fixtures exist and role checks fail closed.
- [ ] `PolicyDecision` records include stable fields and are appendable.
- [ ] `operator_action` supports `enforced` and `record_only`.
- [ ] `disable_scenario`, `disable_tool_policy`, and `quarantine_bunch` are enforced.
- [ ] Raw evidence access defaults to redacted and requires actor, purpose, Bunch ref, and evidence ref.
- [ ] Business users cannot receive raw evidence access.
- [ ] Metrics records can be written and summarized locally.
- [ ] `check-sandbox` CLI passes.
- [ ] `metrics-summary` CLI emits the required summary keys.
- [ ] Unsupported question, missing file, empty file, missing column, non-numeric revenue, and tool policy denial have end-to-end governed failure sequence tests.
- [ ] No failure path ends as false `completed`.
- [ ] `sales_channel_analysis` remains non-production-selectable.
- [ ] No real external integration is enabled.
- [ ] Documentation references this plan and the Developer Sandbox Implementation Contract accurately.

## Documentation Synchronization

When this plan is implemented or changed materially, check these documents:

- `docs/numbered-reference/01-document-index.md`
- `docs/numbered-reference/11-agent-ready-project-build-plan.md`
- `docs/powerbanana-current-design.md`

Rules:

- `12-developer-sandbox-implementation-contract.md` remains the normative implementation contract.
- `13-developer-sandbox-implementation-plan.md` remains the ordered implementation plan.
- If this plan and the contract conflict, correct this plan or explicitly update the contract first.
