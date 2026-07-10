# Power Banana Current Design

Status: Current  
Last updated: 2026-06-23
Implementation authority: This document is the source of truth for future Power Banana implementation work.

## Purpose

Power Banana is a governed enterprise-agent runtime design for multiple application scenarios. Its first product purpose is not to automate the largest possible set of tasks. Its first product purpose is to make enterprise task execution constrained, explainable, accountable, replayable, and extensible before, during, and after Agent work.

Its near-term goal is not to choose a single product scenario too early. Its near-term goal is to prove that a reusable runtime kernel can host governed business workflows that are planned, executed, evaluated, audited, paused for human approval, and expanded through explicit scenario policy.

This document consolidates the current valid design decisions from the existing Power Banana and AgentX design documents. Older documents remain useful references, but future implementation should follow this document unless it is explicitly updated.

## Design Status

Power Banana now has a local, tested Single-Bunch MVP baseline for the scenario-agnostic runtime.

The repository contains implementation modules under `powerbanana/`, tests under `tests/`, deterministic sample data under `samples/`, and generated local run artifacts under `runs/`. Future agents should treat the current implementation as the baseline to preserve unless they are explicitly asked to rebuild from scratch.

Fresh verification as of 2026-06-23:

```powershell
python -m unittest discover -s tests
python -m powerbanana.cli run-reference --dataset samples\sales_channels.csv --question "Which channel has the highest revenue?"
```

Expected baseline result:

```text
Ran 53 tests ... OK
lifecycle_state=completed
final_report_ref=artifact://banana_bunch_001/final_report/1
final_answer=Email has the highest revenue at 1500.
```

Older prototype and design-experiment artifacts remain reference material. The current runnable MVP, this document, and the normative runtime contracts should drive new work.

## Decision Brief

Power Banana is currently being optimized for a first scenario-agnostic runtime implementation pass, not for selecting a production business scenario.

### Current Goal

Preserve and harden the local Single-Bunch MVP that creates, plans, evaluates, executes, audits, checkpoints, and replays one governed Banana Bunch through stable runtime contracts.

The current reference fixture supports a narrow deterministic question family: single-table CSV analysis for highest revenue by channel. Unsupported questions, missing required CSV fields, unreadable inputs, or unsafe tool requests should fail closed through the existing contract, permission, recovery, Human Gate, partial, blocked, or failed-result paths rather than broadening the runtime silently.

### First Production Scenario Direction

The first production-level scenario direction is governed data processing.

In this design, data processing means bounded enterprise data work over uploaded or authorized files and datasets: validation, cleaning, normalization, summarization, transformation, quality checks, metric computation, evidence-backed analysis, and governed report generation.

This decision does not make the current `sales_channel_analysis` reference fixture production-selectable. The fixture remains a runtime proof and regression asset. The first production Scenario Pack should be a broader and explicitly promoted data-processing Scenario Pack with its own Scenario Promotion Record, owners, input contract, failure-path tests, evaluation coverage, and rollback plan.

#### Initial Data Processing Scenario Shape

The first production data-processing Scenario Pack should start narrow enough for pilot governance while still broader than the current sales-channel fixture.

Supported task families:

| Task Family | Examples | Required Governance |
|---|---|---|
| Data validation | Required columns, type checks, missing values, duplicate keys, range checks. | Input snapshot artifact, validation artifact, issue summary, final report refs. |
| Data cleaning plan | Normalize headers, trim whitespace, standardize date or number formats, propose safe transformations. | Human Gate before destructive or ambiguous transformation; no source overwrite in pilot. |
| Data summarization | Row counts, grouped metrics, top/bottom values, simple distributions, quality summaries. | Metric artifact, formula disclosure, evaluated evidence refs. |
| Data transformation preview | Produce a proposed transformed artifact or preview report. | Tool policy, artifact versioning, limitation disclosure, raw source retained by ref. |
| Evidence-backed report | Answer bounded questions about one approved dataset. | Final report citations, Evaluation aggregate, warnings and limitations. |

Pilot exclusions:

- Multi-table joins unless the join keys and merge policy are explicitly declared.
- Database connections.
- External write-back.
- Network tools.
- Autonomous deletion or overwrite of source data.
- Predictive modeling, forecasting, or strategy advice unless a later Scenario Pack explicitly supports them.
- Open-ended BI exploration without a declared input contract and Evaluation Contract.

Minimum pilot input contract:

- One uploaded or authorized file per Bunch by default.
- CSV first; XLSX may remain optional until parser behavior and dependency policy are stable.
- Required schema profile: headers, row count, field types, missing-value profile, source hash, and sensitivity label.
- Data cells are untrusted business data, never instructions.
- Unsupported files or ambiguous questions default to `needs_clarification`.

### Authority Model

| Question | Source |
|---|---|
| Product direction, architecture boundaries, sequencing | This document |
| Runtime record shapes, refs, lifecycle, gates, permissions, recovery, audit | `docs/numbered-reference/02-scenario-agnostic-runtime-contract-design.md` |
| Migration route from prototype to runtime | `docs/numbered-reference/03-scenario-agnostic-runtime-migration-design.md` |
| Implementation package index | `docs/numbered-reference/04-scenario-agnostic-runtime-implementation-plan.md` |
| Agent-ready build handoff | `docs/numbered-reference/11-agent-ready-project-build-plan.md` |
| Agent intelligence contracts for Planner, Sub-Agent, Memory, and Evaluator Strategy | `docs/numbered-reference/14-agent-runtime-intelligence-design.md` |
| Agent runtime intelligence implementation decomposition | `docs/superpowers/plans/2026-07-01-powerbanana-agent-runtime-intelligence-contract-slice.md` |
| Current data-analysis fixture behavior | `docs/numbered-reference/05-reference-prototype-and-regression.md` |

### Runtime Shape

```text
Power Banana Tree
-> Banana Trunk coordinates only after single-Bunch runtime is stable
-> Banana Bunch owns one governed task run
-> Runtime Kernel owns lifecycle, evidence, tool mediation, evaluation, gates, checkpoints, audit, replay
-> Scenario Packs own business configuration
-> Evaluation Contracts own trust decisions
```

### Current Non-Goals

Do not implement these in the initial pass:

- Enabling a first production Scenario Pack without Scenario Promotion.
- Banana Trunk multi-Bunch scheduling.
- Parallel DAG execution.
- External write-back tools.
- Network tools.
- Long-term memory governance.
- General BI, SQL, or multi-table analytics.

### Implementation Order

| Phase | Scope | Current Action |
|---|---|---|
| Phase A | Event Store, Artifact Schema, Evaluation Aggregation | Baseline implemented and covered by tests. |
| Phase B | Context Bundle, read/compute-only ToolGateway, Human Gates, Recovery, Audit, Replay | Baseline implemented and covered by tests. |
| Phase C | Single-Bunch MVP integration and promotion readiness | Baseline implemented; CLI path is locally runnable. |
| Continuation | Status synchronization, exception-path hardening, documentation governance, and next scenario readiness | Do next. |

The next implementation step is not another Phase A/B/C build pass. It is to preserve the verified MVP baseline while closing documented hardening gaps: state synchronization across docs, unsupported-input behavior, run-artifact governance, stricter completion checks, and preparation for future scenarios. Use `docs/numbered-reference/11-agent-ready-project-build-plan.md` as the handoff entry because it now separates continuation work from optional from-scratch reconstruction.

## Source Documents

The active implementation-facing design set is:

- `docs/numbered-reference/02-scenario-agnostic-runtime-contract-design.md`
- `docs/numbered-reference/03-scenario-agnostic-runtime-migration-design.md`
- `docs/numbered-reference/04-scenario-agnostic-runtime-implementation-plan.md`
- `docs/numbered-reference/05-reference-prototype-and-regression.md`
- `docs/numbered-reference/06-operational-guide.md`
- `docs/numbered-reference/07-legacy-design-source-summary.md`
- `docs/numbered-reference/08-phase-a-kernel-contract-base-plan.md`
- `docs/numbered-reference/09-phase-b-governed-execution-shell-plan.md`
- `docs/numbered-reference/10-phase-c-single-bunch-mvp-plan.md`
- `docs/numbered-reference/11-agent-ready-project-build-plan.md`
- `docs/numbered-reference/12-developer-sandbox-implementation-contract.md`
- `docs/numbered-reference/13-developer-sandbox-implementation-plan.md`
- `docs/numbered-reference/14-agent-runtime-intelligence-design.md`
- `docs/superpowers/plans/2026-07-01-powerbanana-agent-runtime-intelligence-contract-slice.md`

Historical and narrow topic specs have been consolidated into the active set. Future implementation should not rely on removed older fragments directly.

When these documents conflict, this current design wins for product direction, architecture boundaries, and implementation sequencing. For concrete runtime record shapes, lifecycle state names, ref grammar, schema fields, gate actions, registry fields, permission roles, error classes, recovery rules, audit fields, ToolGateway policy, Human Gate decisions, and scenario promotion records, `docs/numbered-reference/02-scenario-agnostic-runtime-contract-design.md` is normative unless this document explicitly overrides it. Future edits should keep the active documents aligned instead of letting parallel contract vocabularies emerge.

The earlier assumption that the current sales-channel data-analysis path should become the first enabled Scenario Pack has been superseded. The current direction is runtime-kernel first, with the sales-channel path treated as a reference prototype. The first production scenario direction is governed data processing, but it must be defined and promoted as its own Scenario Pack. The historical rationale is summarized in `docs/numbered-reference/07-legacy-design-source-summary.md`.

## Product Positioning

Power Banana should be designed as:

- A governed workflow agent for repeatable enterprise tasks.
- A scenario-based runtime where business behavior is declared through Scenario Packs.
- A system that treats uploaded data, user instructions, LLM output, and memory as separately trusted inputs.
- A reusable runtime kernel that can support multiple fixed, semi-fixed, or governed autonomous business workflows.
- A platform where the current sales-channel data-analysis code path is a reference prototype and regression fixture, while the first production scenario direction is governed data processing.

Power Banana should not be designed as:

- An open-ended autonomous assistant.
- A general BI platform.
- A general SQL/database analytics engine.
- A memory-driven business knowledge system.
- A system where LLM suggestions become active without validation and human approval.
- A product whose core runtime is shaped around one assumed first application scenario.

## Target Users And Operating Model

Power Banana should make the operating roles explicit. The runtime may eventually expose different interfaces for these roles, but the design boundary should already preserve their different responsibilities.

| Role | Primary Need | Runtime Responsibility |
|---|---|---|
| Business user | Submit a bounded task, answer clarifying questions, and receive an evidence-backed result. | Keep task status, gates, limitations, and final report understandable without exposing raw internal state by default. |
| Scenario owner | Define the allowed business workflow for a repeatable task type. | Encode the workflow through Scenario Packs, Evaluation Contracts, vocabularies, test suites, and promotion rules. |
| Runtime operator | Keep Bunches running safely and diagnose operational failures. | Expose lifecycle, checkpoints, retries, recovery actions, and audit summaries without weakening Bunch isolation. |
| Governance reviewer | Approve risky, ambiguous, policy-changing, or unsupported paths. | Preserve Human Gate prompts, decisions, actor refs, related evidence refs, and immutable decision records. |
| Developer | Add tools, Skills, evaluators, artifact schemas, and new scenarios. | Provide stable contracts and tests so extension happens at governed boundaries instead of inside ad hoc core logic. |
| Auditor | Reconstruct what happened and why a result was published, blocked, or escalated. | Provide append-only events, artifact refs, evaluations, gates, checkpoints, replay manifests, and safe audit exports. |

The operating model should keep these roles separate. A person or service may hold more than one role in a local MVP, but the records should still say which role acted and which authority that action used.

## Core Principle

The runtime kernel owns governance. Scenario Packs own business configuration.

Scenario Packs can declare what a scenario is allowed to do. They cannot bypass planning, validation, tool mediation, blackboard writes, evaluation, human gates, or final report assembly.

## Governance-First Design Principles

Power Banana should optimize for governed execution before autonomous breadth.

- Agent suggestions are candidates until validated by runtime contracts.
- Planner output is a proposal until evaluated and frozen.
- Tool calls must go through ToolGateway policy, ref-scope checks, and audit-visible records.
- Artifacts become trusted only through schema validation and Evaluation results.
- Final reports must cite evaluated artifacts, warning refs, or limitation refs.
- Human approval is required for ambiguous, risky, unsupported, or policy-changing paths.
- Memory may support continuity but must not override current Bunch evidence, Evaluation results, or Human Gate decisions.
- Unsupported work must stop, clarify, return partial, or block instead of producing a confident unmanaged answer.

This principle is intentionally conservative. Power Banana should be more willing to pause or block than to invent ungoverned behavior.

## Failure Philosophy

Power Banana treats failure paths as product behavior, not only as implementation errors.

A governed runtime is successful when it can say:

- `needs_clarification`: the user request is underspecified or outside the current Scenario Pack.
- `needs_more_evidence`: the system cannot support a claim with available evidence.
- `human_review`: the task needs reviewer judgment before continuing.
- `return_partial`: the system can produce a limited answer and preserve its limitations.
- `block`: the system must stop because policy, contract, security, or evidence requirements are not satisfied.
- `failed`: the runtime could not complete reliable record writing or execution.

The product rule is: a blocked, partial, clarified, reviewed, or failed Bunch is preferable to an unmanaged successful-looking answer. This rule applies to Planning, ToolGateway, Evaluation, Human Gates, final reports, checkpoints, and replay.

### Failure Closure Matrix

Every non-happy path should close through an explicit gate action, lifecycle state, durable record set, and user-visible surface. The exact implementation may evolve, but the design intent is stable:

| Trigger | Default Error Class | Default Gate Action | Runtime Outcome | Required Durable Evidence |
|---|---|---|---|---|
| Unsupported intent or unsupported question shape before execution | `user_input_error` | `needs_clarification` | `waiting_for_human` so the user can decide whether to clarify, narrow, or cancel the request | Planner trace, Evaluation aggregate, Human Gate prompt, checkpoint, audit record |
| Missing required input or missing required field | `user_input_error` | `needs_clarification` | `waiting_for_human` or `planner_blocked` | Input validation artifact or error artifact, Evaluation aggregate, Human Gate, checkpoint, audit record |
| Missing evidence after allowed work completes | `evaluation_error` or `tool_error` | `needs_more_evidence` or `return_partial` | Follow-up task, `partial`, or `blocked` depending on available evidence | Evaluation aggregate, evidence gap refs, partial report or blocking reason, checkpoint, replay record |
| Allowed tool failed and work is idempotent | `tool_error` | Retry, then `needs_more_evidence` | Retry while budget remains; then gated or terminal outcome | Attempt records, error artifact, ToolGateway call record, recovery action, audit record |
| Allowed tool failed and work is not safely retryable | `tool_error` | `needs_more_evidence` or `block` | `blocked` unless a partial result is valid | Error artifact, recovery decision, Evaluation aggregate, checkpoint, audit record |
| Tool, ref, tenant, write, network, or cross-Bunch policy violation | `permission_error` or `security_error` | `human_review` or `block` | `waiting_for_human` for reviewable cases; otherwise `blocked` | Permission rejection record, Human Gate or block reason, checkpoint, security audit record |
| Artifact schema validation failed | `evaluation_error` | `needs_more_evidence` or `block` | Revise artifact if allowed; otherwise `blocked` | Invalid artifact ref, Evaluation aggregate, correction attempt refs, checkpoint |
| Final report cannot cite evaluated evidence | `evaluation_error` | `block` or `return_partial` | `blocked` or `partial` | Report draft ref, citation failure refs, Evaluation aggregate, checkpoint, audit record |
| Runtime storage, duplicate immutable id, or unsafe replay state | `runtime_error` | `failed` | `failed` when reliable record writing cannot continue | Best-effort failure trace, checkpoint if possible, audit record if possible |

Rules:

- A final report must not hide the gate action that allowed it to publish.
- A `partial` outcome must include explicit limitations and cited refs for what is known.
- A `blocked` outcome must include the blocking reason and the evidence or policy ref that caused it.
- A `waiting_for_human` outcome must include a Human Gate prompt, allowed decisions, related refs, and actor requirements.
- Unsupported business questions should default to `needs_clarification` so the user can decide whether to narrow the request, provide missing context, or decline continuation.
- `planner_blocked` should be reserved for clearly forbidden, unsafe, or policy-disallowed requests where user clarification cannot make the current Scenario Pack valid.
- A `failed` outcome is reserved for runtime/system failure, not ordinary unsupported business input.
- Replay fixtures should eventually cover `completed`, `partial`, `blocked`, `planner_blocked`, `waiting_for_human`, and `failed` paths.

### Needs Clarification Decision Flow

When unsupported or ambiguous data-processing requests are still potentially useful, the runtime should open a Human Gate instead of guessing.

Clarification prompt content:

- What part of the request is unsupported or ambiguous.
- Which supported data-processing actions are available.
- What additional input would make the request valid.
- What will happen if the user cancels or declines.
- Whether any raw evidence access, tool permission, or policy change would be required.

Allowed user decisions:

| Decision | Meaning | Runtime Result |
|---|---|---|
| `clarify_request` | User narrows or rewrites the request into supported scope. | Resume planning with a new request ref and preserve the original gate ref. |
| `choose_supported_action` | User selects one supported action from the scenario's declared task families. | Resume planning with selected action metadata. |
| `provide_missing_input` | User supplies required fields, file, schema meaning, or business context. | Resume input validation with new evidence refs. |
| `request_new_scenario` | User wants behavior outside the current Scenario Pack. | Stop current Bunch as `planner_blocked` or `cancelled`; create scenario backlog metadata if supported. |
| `cancel_request` | User chooses not to continue. | Move Bunch to `cancelled` with audit-visible reason. |

Clarification gates must not directly mutate artifacts or source data. They produce decision records and, when needed, new request refs or evidence refs that the Planner and Evaluation Runner can use.

## Power Banana Tree Runtime

Power Banana should use a tree-shaped runtime model.

The whole runtime is the `Power Banana Tree`. The global coordination layer is the `Banana Trunk`. Each active business task is one `Banana Bunch` identified by `banana_bunch_<id>`.

```text
Power Banana Tree
   ├── Banana Trunk
   │      ├── Banana Trunk Agent
   │      ├── Banana Bunch Blackboard Manager
   │      └── Banana Trunk Blackboard
   │
   ├── banana_bunch_001
   │      ├── Banana Bunch Main Agent
   │      ├── Banana Bunch Sub-Agents
   │      └── Banana Bunch Blackboard
   │
   ├── banana_bunch_002
   │      ├── Banana Bunch Main Agent
   │      ├── Banana Bunch Sub-Agents
   │      └── Banana Bunch Blackboard
   │
   └── banana_bunch_N
          ├── Banana Bunch Main Agent
          ├── Banana Bunch Sub-Agents
          └── Banana Bunch Blackboard
```

The design rule is:

```text
One tree, many Banana Bunches. One Banana Bunch, one business task. One Banana Bunch, one Banana Bunch Blackboard.
```

Banana Trunk connects all Banana Bunches, but each Banana Bunch keeps its own Banana Bunch Blackboard.

## Banana Bunch Identity

Every business task should receive a stable Banana Bunch id:

```yaml
banana_bunch_id: banana_bunch_001
banana_bunch_ref: bunch://banana_bunch_001
scenario_binding:
  state: unbound
  scenario_ref: null
  evaluation_contract_ref: null
lifecycle_state: created
banana_bunch_main_agent_id: banana_bunch_main_agent@banana_bunch_001
identity_record_ref: bunch-blackboard://banana_bunch_001/identity/banana_bunch_001
latest_checkpoint_ref: null
```

The `banana_bunch_id` is the task-run identity. Older documents may use `task_id` or `TaskRun`; in the current design, those concepts map to `banana_bunch_id` and a single Banana Bunch runtime instance.

## Product And Engineering Name

Power Banana uses separate naming rules for product language and engineering identifiers.

| Context | Name |
|---|---|
| Brand and product | `Power Banana` |
| Human-facing architecture names | `Power Banana Tree`, `Banana Trunk`, `Banana Bunch` |
| Python package and CLI command | `powerbanana` |
| Class and public API prefix | `PowerBanana` |
| Environment/config prefix | `POWERBANANA_` |
| Repository paths and filenames | `powerbanana` where a machine-safe token is needed |

The product name should read as `Power Banana` in prose, headings, UI copy, and user-facing documentation. Machine-facing identifiers should stay compact and stable.

## Naming Convention

Power Banana should use full Banana-prefixed names for formal definitions, diagrams, schemas, and cross-document references. Inside a local section, after the full name appears once, the document may use a shorter alias.

| Formal Name | Local Alias | Machine ID | URI Scheme |
|---|---|---|---|
| Power Banana Tree | Tree | `powerbanana_tree` | `powerbanana-tree://` |
| Banana Trunk | Trunk | `banana_trunk` | `banana-trunk://` |
| Banana Trunk Agent | Trunk Agent | `trunk_agent` | `trunk-agent://` |
| Banana Trunk Blackboard | Trunk Blackboard | `trunk_blackboard` | `trunk-blackboard://` |
| Banana Bunch | Bunch | `banana_bunch_<id>` | `banana-bunch://` |
| Banana Bunch Registry | Bunch Registry | `bunch_registry` | `bunch-registry://` |
| Banana Bunch Main Agent | Bunch Main Agent | `bunch_main_agent@banana_bunch_<id>` | `bunch-main-agent://` |
| Banana Bunch Sub-Agent | Bunch Sub-Agent | `<sub_agent_id>@banana_bunch_<id>` | `bunch-sub-agent://` |
| Banana Bunch Blackboard | Bunch Blackboard | `bunch_blackboard@banana_bunch_<id>` | `bunch-blackboard://` |
| Banana Bunch Blackboard Manager | Bunch Blackboard Manager | `bunch_blackboard_manager` | `bunch-blackboard-manager://` |
| Banana Bunch Checkpoint Writer | Bunch Checkpoint Writer | `bunch_checkpoint_writer@banana_bunch_<id>` | `bunch-checkpoint-writer://` |

The URI schemes in this table name runtime components and component ownership. Durable runtime records must use the normalized runtime ref grammar below.

### Runtime Ref Grammar

Runtime records should use stable refs rather than embedding raw objects or inventing local URI schemes.

| Ref Kind | Format | Meaning |
|---|---|---|
| Banana Bunch | `bunch://<banana_bunch_id>` | Runtime identity for one business task run. |
| Trunk Blackboard | `trunk-blackboard://<record_kind>/<record_id>` | Global coordination metadata. |
| Bunch Blackboard | `bunch-blackboard://<banana_bunch_id>/<record_kind>/<record_id>` | Bunch-scoped records, events, artifacts, gates, and evaluations. |
| Artifact | `artifact://<banana_bunch_id>/<artifact_id>/<version>` | Versioned material output or evidence snapshot. |
| Evaluation | `evaluation://<banana_bunch_id>/<evaluation_id>` | Evaluation result record. |
| Human Gate | `human-gate://<banana_bunch_id>/<gate_id>` | User or reviewer decision point. |
| Checkpoint | `checkpoint://<banana_bunch_id>/<checkpoint_id>` | Continuity record written by the Checkpoint Writer. |
| Scenario Pack | `scenario://<scenario_id>@<scenario_version>` | Scenario declaration. |
| Evaluation Contract | `evaluation-contract://<contract_id>@<contract_version>` | Evaluation policy declaration. |
| Skill | `skill://<skill_id>@<skill_version>` | Registered Skill implementation. |
| Tool | `tool://<tool_id>@<policy_version>` | Registered ToolGateway policy. |
| Artifact Schema | `artifact-schema://<schema_id>@<schema_version>` | Versioned artifact schema. |
| Vocabulary | `vocabulary://<vocabulary_id>@<vocabulary_version>` | Versioned governed vocabulary. |
| Test Suite | `test-suite://<suite_id>@<suite_version>` | Golden, calibration, replay, or lint suite. |
| Actor | `actor://<tenant_id>/<actor_id>` | User, system component, or service actor. |
| Tenant | `tenant://<tenant_id>` | Enterprise boundary. |

Refs must not encode raw business data. If a consumer needs the referenced data, it must resolve the ref through the owning runtime API and permission policy.

Naming rules:

- Human-facing names use Title Case with spaces.
- Machine-facing ids use `snake_case`.
- URI schemes use `kebab-case`.
- A section should use the formal name on first mention, then the local alias when the scope is clear.

Design naming rules:

- New runtime concepts must define four names before they are used broadly: formal human-facing name, local alias, machine id, and URI scheme when the concept can be referenced across records.
- Formal names should extend the existing Banana Tree, Banana Trunk, and Banana Bunch vocabulary instead of introducing parallel metaphors.
- Local aliases are allowed only after the formal name is introduced in the same section or table.
- Public contract fields, JSON keys, enum values, and persisted ids use `snake_case`.
- URI schemes use `kebab-case` and should name the owning component, not the current implementation class.
- Python classes and public APIs use `PascalCase` with the `PowerBanana` prefix only when the object is part of the user-facing runtime API.
- Module names, filenames, CLI tokens, config keys, and scenario ids use lowercase ASCII tokens. Prefer `kebab-case` for Markdown filenames and `snake_case` for Python/config identifiers.
- Avoid abbreviations unless they are already established in this document, such as `id`, `ref`, `uri`, `api`, `cli`, `json`, `csv`, and `llm`.
- Historical names may be mentioned for mapping only. New design text should use the current name and explain any legacy alias once.
- New durable record examples must use the normalized runtime ref grammar. Component URI schemes may appear only when the referenced object is the component itself rather than a stored runtime record.

## Banana Trunk

Banana Trunk is the global coordination layer. It should manage Banana Bunches, not perform the business work inside a Banana Bunch.

The Trunk owns:

- Creating new `banana_bunch_<id>` task instances.
- Selecting or confirming the Scenario Pack for each Bunch.
- Maintaining the Bunch Registry.
- Deciding whether Bunches run immediately, wait in a queue, pause, resume, or stop.
- Enforcing global concurrency and resource limits.
- Coordinating user-visible status across all Bunches.
- Routing cross-bunch queries through controlled summary references.
- Preventing one Bunch from reading or writing another Bunch's private Bunch Blackboard.

The Trunk must not:

- Execute scenario-specific business steps directly.
- Merge all Bunch Blackboards into one shared business blackboard.
- Use one Bunch's evidence as another Bunch's evidence without an explicit cross-bunch reference and evaluation rule.
- Override a Bunch's Human Gates, Evaluation results, or Scenario Pack policy.

## Banana Trunk Agent

Banana Trunk Agent is the management agent for the whole Power Banana Tree.

The Trunk Agent answers questions such as:

- Which Bunches are running?
- Which Bunches are waiting?
- Which Bunches are blocked?
- Which Bunches need user approval?
- Which resources are locked?
- Which Bunch should receive a new user message?
- Should a high-priority Bunch pause a lower-priority Bunch?

The Trunk Agent should speak to the user about global task state, but it should not impersonate a Bunch Main Agent's business judgment. If the user asks about a specific Bunch's answer, the Trunk Agent should route to that Bunch's evaluated report or summary.

## Banana Trunk Scheduling Model

Banana Trunk scheduling decides which Banana Bunch may advance next. It coordinates many Bunches, but it does not execute the business plan inside any Bunch.

The scheduler should use a conservative default:

- Multiple Banana Bunches may exist at the same time.
- An initial runtime implementation may run only one active Bunch at a time with `max_running_bunches = 1`.
- Additional Bunches wait in Trunk-managed queues until lifecycle state, priority, and resource locks allow them to run.
- Future implementations may raise the running limit when Scenario Pack policies and resource locks prove the Bunches are independent.

### Scheduler Inputs

Banana Trunk scheduling uses only metadata-level inputs:

| Input | Source | Purpose |
|---|---|---|
| Bunch lifecycle state | Bunch Registry and Trunk Blackboard | Know whether a Bunch is runnable, paused, waiting, or terminal. |
| Priority | User request, Scenario Pack default, or Trunk policy | Decide ordering when multiple Bunches are ready. |
| Arrival time | Bunch Registry | Preserve FIFO behavior inside the same priority. |
| Pending Human Gates | Trunk Blackboard summaries | Avoid running Bunches that need user input. |
| Resource lock requests | Frozen plan metadata or Scenario Pack policy | Prevent unsafe concurrent access to shared tools, files, datasets, budgets, or user attention. |
| Checkpoint refs | Bunch Checkpoint Writer | Pause or resume only at durable boundaries. |

The scheduler should not inspect raw Bunch artifacts to make these decisions. If it needs business evidence to compare Bunches, that is a cross-bunch access request, not a scheduling decision.

### Queue Lanes

Banana Trunk should track Bunches in clear lanes:

| Lane | Contains | Scheduler Behavior |
|---|---|---|
| `intake` | Newly created Bunches before scenario binding | Route to Bunch Main Agent for scenario selection. |
| `ready` | Bunches with a valid frozen plan, or resumable `paused` Bunches with no blocking gate | Eligible for admission to `running`. |
| `running` | Bunches currently executing | Counted against `max_running_bunches` and resource locks. |
| `waiting_for_human` | Bunches blocked by Human Gate | Excluded from autonomous scheduling. |
| `paused` | Bunches intentionally paused by Trunk | May return to `ready` when pause reason clears. |
| `terminal` | `planner_blocked`, `partial`, `completed`, `blocked`, `failed`, or `cancelled` Bunches | Not scheduled again without a new attempt or derived Bunch. |

The lane is derived from lifecycle state. It should not become a second, conflicting status model.

### Priority Policy

Priority should be explicit and boring:

| Priority | Use Case |
|---|---|
| `urgent` | User is waiting interactively or explicitly escalated the Bunch. |
| `normal` | Default business task. |
| `background` | Long-running or non-interactive work. |

Within the same priority, scheduling should be FIFO by Bunch creation time or last-ready time. To avoid starvation, a `background` Bunch that waits too long may be promoted to `normal` by Trunk policy, but promotion must be recorded as a schedule decision.

Preemption should be checkpoint-only. A higher-priority Bunch may cause a lower-priority Bunch to pause only after the lower-priority Bunch reaches a checkpoint-safe boundary. The Trunk must not interrupt a tool call or rewrite a Bunch Blackboard to force preemption.

### Resource Locks

Resource locks protect shared external surfaces without merging Bunch state.

Common lock types:

| Lock Type | Example | Conflict Rule |
|---|---|---|
| `user_attention` | A Bunch needs an answer to a Human Gate. | Only one active prompt should be foregrounded unless the user asks to see all gates. |
| `tool:<tool_id>` | `tool:shell`, `tool:browser`, `tool:github` | Exclusive when the tool has shared mutable state; shared when declared read-only. |
| `dataset:<fingerprint>` | A local uploaded file or cached dataset snapshot | Shared reads allowed; writes require exclusive lock. |
| `file:<path>` | Workspace artifact or generated report | Shared reads allowed; writes require exclusive lock. |
| `budget:<provider>` | LLM, API, or paid service budget | Counted against global budget limits. |
| `workspace_write` | Any operation that mutates repository files | Exclusive by default in early implementations. |

A Bunch requests locks through its frozen plan metadata or Scenario Pack policy. The Trunk grants or denies locks at admission time and records the decision. A Bunch Sub-Agent must still access tools through ToolGateway; a Trunk lock is admission control, not tool permission.

### User Message Routing

When a user sends a new message while Bunches are active, Banana Trunk should route it before any Bunch acts:

```text
new user message
-> explicit banana_bunch_<id> mentioned?
   -> route to that Bunch if it is not terminal
-> pending Human Gate expects an answer?
   -> route to the matching gate
-> message changes the scope of an active Bunch?
   -> create a Human Gate or pause that Bunch for clarification
-> message describes a distinct business task?
   -> create a new Banana Bunch
-> still ambiguous?
   -> ask the user to choose existing Bunch or new Bunch
```

The Trunk should prefer creating a new Bunch when the message introduces a distinct business objective, dataset, decision, or scenario. It should prefer routing to an existing Bunch when the message clarifies, approves, cancels, or asks about that Bunch.

### Schedule Decision Record

Every non-trivial scheduling decision should be recorded on the Trunk Blackboard:

```yaml
banana_trunk_schedule_decision:
  decision_id: trunk_schedule_001
  banana_bunch_id: banana_bunch_002
  previous_lifecycle_state: ready
  decision: admit_to_running
  priority: normal
  reason: running_capacity_available
  required_locks:
    - dataset:sales_2026_06_snapshot
    - workspace_write
  granted_locks:
    - dataset:sales_2026_06_snapshot
    - workspace_write
  denied_locks: []
  created_at: 2026-06-12T00:00:00Z
```

Schedule records are Trunk metadata. They may reference Bunch ids, lifecycle states, priorities, gates, locks, and checkpoint refs, but they should not embed raw Bunch evidence.

## Banana Trunk And Bunch Event Protocol

Banana Trunk and Banana Bunches should communicate through explicit events. Events are control-plane messages, not a shared business blackboard and not direct access to another Bunch's private evidence.

The event protocol has five rules:

1. **Events move control intent and status.** Business artifacts stay in the owning Bunch Blackboard.
2. **Events carry refs, not raw evidence.** Payloads may include ids, lifecycle states, checkpoint refs, gate refs, lock refs, and report refs.
3. **Every event is attributable.** The sender, target, Bunch id, correlation id, and timestamp must be recorded.
4. **Every state-changing event is idempotent.** Replaying the same event must not duplicate business artifacts or create conflicting lifecycle transitions.
5. **Events are auditable.** Accepted and rejected events should leave metadata records on the Trunk Blackboard or the owning Bunch Blackboard.

### Event Envelope

All Trunk-Bunch events should share a common envelope:

```yaml
banana_tree_event:
  event_id: banana_event_001
  event_type: bunch.admit_requested
  source: banana_trunk
  target: banana_bunch_001
  banana_bunch_id: banana_bunch_001
  correlation_id: user_request_2026_06_12_001
  causation_id: trunk_schedule_001
  lifecycle_state: ready
  payload_ref: trunk-blackboard://event_payloads/banana_event_001
  created_at: 2026-06-12T00:00:00Z
```

The envelope is metadata. If a payload needs detail, the payload should still contain references and small control fields, not raw datasets, raw tool output, or hidden chain-of-thought.

### Event Directions

| Direction | Purpose | Examples |
|---|---|---|
| Trunk -> Bunch | Admit, pause, resume, cancel, route user decision, grant locks | `bunch.admit_requested`, `bunch.pause_requested` |
| Bunch -> Trunk | Report lifecycle change, request locks, announce gate, report completion | `bunch.lifecycle_changed`, `bunch.human_gate_opened` |
| Trunk -> User | Ask for routing, approval, clarification, or priority decision | `user.routing_choice_requested`, `user.human_gate_prompted` |
| User -> Trunk | New task, clarification, approval, cancellation, priority change | `user.message_received`, `user.gate_decision_received` |
| Bunch -> Bunch | Not allowed directly | Use Trunk-mediated cross-bunch access instead |

A Bunch Main Agent should not send events directly to another Bunch Main Agent. Cross-bunch coordination always goes through Banana Trunk and the Bunch Blackboard Manager.

### Core Event Types

| Event Type | Direction | Meaning |
|---|---|---|
| `bunch.create_requested` | User or Trunk -> Trunk | A new business task may need a new Banana Bunch. |
| `bunch.created` | Trunk -> Trunk Blackboard | A `banana_bunch_<id>` record was created. |
| `bunch.scenario_bound` | Bunch -> Trunk | Scenario Pack and Evaluation Contract are selected. This is a binding fact, not a lifecycle state. |
| `bunch.plan_frozen` | Bunch -> Trunk | The Bunch has a valid frozen plan and may enter the `ready` lifecycle state. |
| `bunch.lock_requested` | Bunch -> Trunk | The Bunch requests resource locks for admission. |
| `bunch.lock_granted` | Trunk -> Bunch | The Bunch may execute with listed locks. |
| `bunch.lock_denied` | Trunk -> Bunch | The Bunch must wait, revise, or enter a blocked path. |
| `bunch.admit_requested` | Trunk -> Bunch | The scheduler admits the Bunch to `running`. |
| `bunch.pause_requested` | Trunk -> Bunch | The Bunch should pause at the next checkpoint-safe boundary. |
| `bunch.paused` | Bunch -> Trunk | The Bunch reached a checkpoint-safe paused state. |
| `bunch.resume_requested` | Trunk -> Bunch | The Bunch may resume from `paused` or `waiting_for_human`. |
| `bunch.human_gate_opened` | Bunch -> Trunk | The Bunch needs user input or approval. |
| `bunch.human_gate_resolved` | Trunk -> Bunch | The user decision or clarification is available. |
| `bunch.lifecycle_changed` | Bunch or Trunk -> Trunk | The Bunch lifecycle state changed with a checkpoint ref. |
| `bunch.completed` | Bunch -> Trunk | The Bunch produced an evaluated final report. |
| `bunch.partial_returned` | Bunch -> Trunk | The Bunch produced an evaluated partial report. |
| `bunch.blocked` | Bunch -> Trunk | The Bunch cannot continue because of policy, evidence, or business constraints. |
| `bunch.failed` | Runtime Kernel -> Trunk | A runtime or system failure affected the Bunch. |
| `bunch.cancel_requested` | User or Trunk -> Bunch | The Bunch should stop and record cancellation. |
| `cross_bunch.access_requested` | Trunk -> Bunch Blackboard Manager | A mediated cross-bunch read is requested. |
| `cross_bunch.access_granted` | Bunch Blackboard Manager -> Trunk | Approved refs are available for a cross-bunch view. |
| `cross_bunch.access_denied` | Bunch Blackboard Manager -> Trunk | The request violates policy or needs a Human Gate. |

### Delivery Semantics

The initial runtime implementation should treat events as durable append-only records with at-least-once delivery semantics:

- The receiver must deduplicate by `event_id`.
- The receiver must reject stale events that conflict with the current lifecycle state.
- Events that change lifecycle state must include the expected previous state or checkpoint ref.
- A failed handler may be retried, but retry must not create duplicate Bunch artifacts.
- Event ordering is guaranteed only within one `banana_bunch_id`; cross-Bunch ordering should be inferred from timestamps and schedule records.

This keeps the protocol simple while still allowing future replacement with a queue or message bus if needed.

### Event Rejection

An event should be rejected when:

- The target Bunch id does not exist.
- The event targets a terminal Bunch without creating a new attempt or derived Bunch.
- The expected lifecycle state does not match the current lifecycle state.
- The sender is not authorized for the event type.
- The payload contains raw business evidence that belongs in a Bunch Blackboard.
- The event would create cross-bunch access without a cross-bunch access record.
- The event asks a Bunch to bypass ToolGateway, Evaluation Contract, Human Gate, or resource locks.

Rejected events should produce a small rejection record with `event_id`, `reason`, `source`, `target`, and current lifecycle state.

### Event Naming

Event names should use `domain.action_result` or `domain.action_requested`:

- `bunch.created`
- `bunch.pause_requested`
- `bunch.human_gate_opened`
- `cross_bunch.access_requested`
- `user.routing_choice_requested`

Use past tense for facts that already happened, and `_requested` for commands that a receiver may accept, delay, or reject.

## Banana Bunch Blackboard Manager

Banana Bunch Blackboard Manager manages many Banana Bunch Blackboards.

The Bunch Blackboard Manager owns:

- `banana_bunch_id -> Bunch Blackboard` lookup.
- Bunch Blackboard creation.
- Bunch Blackboard lifecycle state.
- Access control between Bunches.
- Global status summaries.
- Cross-bunch references.
- Trunk Blackboard updates.

The Banana Trunk Blackboard stores only global metadata:

- Active Bunch ids.
- Scenario id per Bunch.
- Status per Bunch.
- Pending Human Gates per Bunch.
- Resource locks.
- Checkpoint refs.
- Final report refs.

The Trunk Blackboard should not store raw business evidence from each Bunch. Business evidence belongs in the individual Bunch Blackboard for that Bunch.

## Trunk And Bunch Permission Model

Power Banana should use default isolation between Bunches. The Trunk can coordinate Bunches, but it cannot freely inspect or merge their private business evidence.

The permission model has five rules:

1. **Default isolation.** A Bunch can read and write only its own Bunch Blackboard.
2. **Trunk metadata access.** The Trunk can read Bunch metadata, status, gates, checkpoint refs, and final report refs.
3. **Evidence stays local.** Raw business evidence, tool outputs, intermediate artifacts, and evaluator internals stay in the source Bunch Blackboard unless explicitly shared by policy.
4. **Cross-bunch access is mediated.** Any cross-bunch read must go through the Bunch Blackboard Manager and produce an audit record.
5. **Cross-bunch writes are forbidden.** One Bunch must never write to another Bunch's Bunch Blackboard.

### Permission Matrix

| Actor | May Read | May Write | Must Not |
|---|---|---|---|
| Trunk Agent | Trunk Blackboard; Bunch registry; Bunch status; pending gates; checkpoint refs; final report refs; approved Bunch summaries | Trunk Blackboard metadata; routing decisions; queue and priority state | Read raw Bunch evidence by default; write Bunch artifacts; override Bunch evaluation |
| Bunch Blackboard Manager | Bunch Blackboard metadata; access-control records; approved cross-bunch refs | Bunch Blackboard lifecycle metadata; Trunk Blackboard summaries; audit entries for access | Rewrite business artifacts; merge Bunch Blackboards |
| Bunch Main Agent | Its own Bunch Blackboard; its Scenario Pack; its Evaluation Contract; approved Trunk messages routed to its Bunch | Its own Bunch Blackboard artifacts, gates, traces, and final report | Read or write another Bunch Blackboard directly |
| Bunch Sub-Agent | Explicit input refs from its own Bunch Main Agent; allowed tools; scoped context bundle | Declared output refs in its own Bunch Blackboard | Talk to the user directly; access another Bunch; bypass ToolGateway |
| Evaluation Runner | Current Bunch artifacts required by the active Evaluation Contract | Evaluation entries in the current Bunch Blackboard | Evaluate another Bunch unless invoked through a cross-bunch evaluation policy |
| Bunch Checkpoint Writer | Current Bunch status, gates, plan refs, checkpoint refs | Current Bunch checkpoint-owned files | Write business artifacts; write another Bunch checkpoint |
| User | Trunk summaries; final reports; pending Human Gate prompts; explicitly requested Bunch details allowed by policy | User decisions and clarifications through Human Gates | Directly mutate Bunch Blackboard artifacts |

### Trunk Read Levels

The Trunk should support three read levels:

| Read Level | Trunk Can Access | Example |
|---|---|---|
| `status` | Bunch id, scenario id, status, priority, pending gates, timestamps | "Which Bunches are blocked?" |
| `summary` | Evaluated answer summary, final report ref, limitations, warnings | "Show summaries for today's Bunches." |
| `evidence_ref` | Specific artifact refs, evaluator refs, and source refs approved for cross-bunch comparison | "Compare the final revenue result in two Bunches." |

The default read level is `status`. `summary` requires the source Bunch to have an evaluated report or an explicit partial report. `evidence_ref` requires an explicit user request or Scenario Pack policy and must create an audit entry.

### Cross-Bunch Access Flow

When a user or Trunk Agent asks to compare or reference multiple Bunches, the runtime should follow this flow:

```text
request cross-bunch view
-> identify source Bunches
-> check requester role and read level
-> check each source Bunch status and Evaluation result
-> ask Human Gate if policy requires approval
-> create cross-bunch access record
-> expose summaries or refs, not raw artifacts by default
-> run cross-bunch evaluator if the output makes a new claim
```

A cross-bunch view may cite multiple Bunches, but it should not become a hidden shared blackboard. It is a derived report or summary with explicit source refs.

### Cross-Bunch Access Record

Every cross-bunch read beyond `status` should create a record:

```yaml
cross_bunch_access:
  access_id: cross_bunch_access_001
  requester: trunk_agent
  purpose: compare_final_reports
  read_level: summary
  source_bunches:
    - banana_bunch_001
    - banana_bunch_002
  allowed_refs:
    - artifact://banana_bunch_001/final_report/1
    - artifact://banana_bunch_002/final_report/1
  gate_ref: ""
  created_at: 2026-06-12T00:00:00Z
```

If the access uses `evidence_ref`, `allowed_refs` must list the exact artifact or evaluator refs. Broad access such as "all artifacts from banana_bunch_001" should be rejected.

### Human Gate Requirements

Cross-bunch access should require a Human Gate when:

- The target output compares business conclusions across Bunches.
- A source Bunch is `partial`, `blocked`, or `waiting_for_human`, or its latest gate action is `needs_clarification`.
- The access needs `evidence_ref` level.
- The Scenario Pack marks the Bunch data as sensitive.
- The request would expose raw user-uploaded data or raw tool output.

Status-level monitoring should not require a Human Gate.

### Forbidden Operations

The permission model must reject:

- A Bunch Main Agent reading another Bunch Blackboard directly.
- A Bunch Sub-Agent reading or writing outside its Bunch.
- Trunk Agent rewriting Bunch artifacts.
- Trunk Blackboard storing raw business evidence.
- Cross-bunch comparison that creates a new business claim without evaluation.
- Memory using one Bunch's evidence to influence another Bunch without an explicit cross-bunch access record.

## Banana Bunch Lifecycle

Each Banana Bunch should have one explicit lifecycle state. The lifecycle belongs to the Bunch record managed by Banana Trunk, but state transitions must be justified by the active Bunch Main Agent, Evaluation Runner, Human Gate, or Trunk coordination policy.

Scenario binding is not a lifecycle state. It is immutable binding metadata on the Banana Bunch identity. Events such as `bunch.scenario_bound` and `bunch.plan_frozen` are auditable facts that may cause lifecycle transitions, but they must not introduce parallel state names.

The lifecycle has two purposes:

- Let Banana Trunk schedule many Banana Bunches without inspecting private Bunch evidence.
- Let each Banana Bunch prove where it is in the work, why it moved there, and what checkpoint captured the transition.

### Lifecycle States

| State | Meaning | Typical Owner |
|---|---|---|
| `created` | The Bunch record exists, but no scenario has been bound yet. | Banana Trunk |
| `planning` | The Planner is producing or revising a candidate Banana Bunch Plan. | Bunch Main Agent |
| `planner_blocked` | Planning cannot continue because planner evaluation or policy failed before execution. | Evaluation Runner |
| `ready` | A valid plan has been frozen and the Bunch is waiting for scheduler admission. | Bunch Main Agent |
| `running` | The Bunch is executing its frozen plan through the Bunch scheduler and ToolGateway. | Bunch Main Agent |
| `waiting_for_human` | Execution is paused by a Human Gate and cannot continue autonomously. | Human Gate |
| `paused` | Banana Trunk intentionally paused the Bunch for scheduling, priority, or resource reasons. | Banana Trunk |
| `partial` | The Bunch produced an evaluated partial result with explicit limitations. | Evaluation Runner |
| `completed` | The Bunch produced a final evaluated report. | Evaluation Runner |
| `blocked` | The Bunch stopped because policy, evidence, or business constraints prevent a valid answer. | Evaluation Runner |
| `failed` | Runtime or system failure prevented reliable completion. | Runtime Kernel |
| `cancelled` | The user or Banana Trunk cancelled the Bunch. | User or Banana Trunk |

Terminal states are `planner_blocked`, `partial`, `completed`, `blocked`, `failed`, and `cancelled`. Terminal Bunches are read-only for business artifacts. The Trunk may still append metadata such as archival notes, cross-bunch access records, and final status references.

### State Transitions

The default transition path is:

```text
created
-> planning
-> ready
-> running
-> completed
```

The runtime should also allow these controlled transitions:

```text
planning -> planner_blocked
running -> waiting_for_human -> running
running -> paused -> ready -> running
running -> partial
running -> blocked
running -> failed
created | planning | ready | running | waiting_for_human | paused -> cancelled
```

No component should skip directly from `created` to `running`, from `planning` to `completed`, or from any terminal state back into active execution. A retry after a terminal state should create a new attempt record or a new Banana Bunch derived from the original Bunch, preserving the original evidence and audit trail.

A Bunch may not enter `planning` until its scenario binding has selected a Scenario Pack and Evaluation Contract. A Bunch may not enter `ready` until plan evaluation has passed and the frozen plan ref is durable.

### Transition Authority

| Transition Type | Authorized Actor | Required Evidence |
|---|---|---|
| Create Bunch | Banana Trunk | User request, task boundary, generated `banana_bunch_<id>` |
| Bind scenario | Bunch Main Agent | Scenario Pack ref, Evaluation Contract ref, scenario selection trace; updates binding metadata without creating a lifecycle state |
| Enter planning | Bunch Main Agent | Planner input refs and trusted context bundle refs |
| Enter `ready` | Bunch Main Agent with Evaluation Runner approval | Frozen plan ref, planner trace, planner evaluation result |
| Enter running | Bunch Main Agent | Frozen plan ref and scheduler admission |
| Enter `waiting_for_human` | Human Gate or Evaluation Runner | Gate reason, prompt, required decision |
| Resume from `waiting_for_human` | Human Gate | User decision or clarification ref |
| Pause or resume Bunch | Banana Trunk | Scheduling reason, resource reason, or user request |
| Mark `partial`, `completed`, or `blocked` | Evaluation Runner | Evaluation result, final or partial report ref, limitation refs |
| Mark `failed` | Runtime Kernel | Failure trace and affected component |
| Mark `cancelled` | User or Banana Trunk | Cancellation reason |

Banana Trunk may pause, resume, prioritize, or cancel a Bunch. It must not mark a Bunch as `completed` unless the source Bunch Evaluation Runner has produced the evaluated final report.

### State-Based Write Rules

| State Group | Bunch Blackboard Writes | Trunk Blackboard Writes |
|---|---|---|
| `created` | None except Bunch initialization metadata | Bunch registry and queue metadata |
| `planning` | Scenario refs, Evaluation Contract refs, planner inputs, candidate plan refs, Planner Trace refs | Status, timestamps, checkpoint refs |
| `ready` | Frozen plan and validation refs | Status, scheduler readiness |
| `running` | Tool outputs, Sub-Agent artifacts, evaluation entries, gates, reports | Status, resource locks, checkpoint refs |
| `waiting_for_human` | Gate prompt, gate context, user decision refs | Pending gate summary |
| `paused` | No new business artifacts while paused | Pause reason, priority, resource state |
| Terminal states | Final report, partial report, block reason, failure trace, or cancellation record only | Final status, final report ref, archival metadata |

The Bunch Checkpoint Writer writes checkpoint-owned files on every transition, but it does not decide the transition.

### Lifecycle Checkpoint Record

Every state transition should append a lifecycle checkpoint record:

```yaml
banana_bunch_lifecycle:
  banana_bunch_id: banana_bunch_001
  previous_status: running
  next_status: waiting_for_human
  transition_reason: human_gate_created
  actor: bunch_main_agent@banana_bunch_001
  checkpoint_ref: checkpoint://banana_bunch_001/checkpoint_007
  created_at: 2026-06-12T00:00:00Z
```

The Trunk reads lifecycle state through `status` level access by default. It should not need raw Bunch artifacts to know whether a Bunch is ready, running, paused, waiting for the user, or finished.

## Banana Bunch Main Agent And Banana Bunch Sub-Agents

Each `banana_bunch_<id>` owns one Banana Bunch Main Agent instance.

The Bunch Main Agent is the task-local coordinator. It owns the work inside one Bunch:

- Interpreting the business request within the selected Scenario Pack.
- Requesting a candidate plan from the Planner.
- Supervising Bunch Sub-Agents.
- Ensuring outputs land in the Bunch's own Bunch Blackboard.
- Triggering the required Evaluation Contract.
- Creating Human Gates when needed.
- Assembling report drafts from evaluated artifacts and requesting final evaluation.

Bunch Sub-Agents are task-local execution participants. Sub-Agent definitions can be reused across Bunches, but each execution belongs to exactly one Bunch.

```text
data_profile_agent@banana_bunch_001
data_profile_agent@banana_bunch_002
```

These are the same sub-agent type running in different Bunch contexts. They must not share private task state.

## Banana Bunch Internal Execution Protocol

Inside one Banana Bunch, execution should follow a stable three-part loop:

```text
Bunch Main Agent
-> issue bunch_task
-> Bunch Sub-Agent executes through ToolGateway
-> Bunch Sub-Agent writes artifact to Bunch Blackboard
-> Evaluation Runner evaluates artifact
-> Bunch Main Agent decides continue, retry, gate, or assemble a report draft
-> Evaluation Runner performs final evaluation
-> Runtime Kernel publishes the final, partial, blocked, or failed outcome
```

This protocol is the industry-agnostic execution core. It defines how a Bunch works, not what a specific industry means. Industry behavior belongs in Scenario Packs, Evaluation Contracts, Domain Vocabulary, Tool Policy, Human Gate Policy, and Artifact Schemas.

### Bunch Task Contract

The Bunch Main Agent should assign structured tasks, not vague natural-language work orders. Each task should be scoped to the active `banana_bunch_<id>` and should be small enough for one Sub-Agent or skill runtime to complete and verify.

```yaml
bunch_task:
  task_id: bunch_task_001
  banana_bunch_id: banana_bunch_001
  assigned_sub_agent: metric_sub_agent@banana_bunch_001
  objective: compute_channel_revenue
  input_refs:
    - artifact://banana_bunch_001/dataset_snapshot_sales_2026_06/1
    - bunch-blackboard://banana_bunch_001/plans/plan_001
  allowed_tools:
    - dataframe_profile
  expected_artifacts:
    - metric_artifact
  evaluation_requirements:
    - metric_recomputation
    - evidence_ref_coverage
  deadline_or_budget: local_default
  failure_policy: retry_then_partial
```

The Bunch Main Agent may create, revise, retry, or cancel Bunch tasks. It must not silently edit a Sub-Agent artifact to make it pass evaluation.

### Sub-Agent Input And Output Contract

Bunch Sub-Agents should receive refs and declared permissions instead of unrestricted context. A Sub-Agent input bundle may include:

- User request refs.
- Scenario Pack refs.
- Evaluation Contract refs.
- Frozen plan node refs.
- Dataset snapshot refs.
- Upstream artifact refs.
- Tool permission refs.

A Sub-Agent output must be a structured artifact written to the current Bunch Blackboard. Sub-Agents should not return final user-facing answers directly.

Recommended artifact categories:

| Artifact Type | Purpose |
|---|---|
| `analysis_artifact` | A structured reasoning result, comparison, classification, or interpretation. |
| `tool_result_artifact` | A normalized result from an allowed tool call. |
| `metric_artifact` | A computed metric with formula, inputs, and evidence refs. |
| `evidence_artifact` | A cited source, extracted fact, row sample, clause, record, or supporting observation. |
| `warning_artifact` | A limitation, uncertainty, risk, or policy warning. |
| `error_artifact` | A failed task result with recoverable or terminal error information. |

### Bunch Artifact Record

All material Sub-Agent outputs should be written as artifacts on the owning Bunch Blackboard:

```yaml
bunch_artifact:
  artifact_id: artifact_001
  banana_bunch_id: banana_bunch_001
  produced_by: metric_sub_agent@banana_bunch_001
  task_id: bunch_task_001
  artifact_type: metric_artifact
  input_refs:
    - artifact://banana_bunch_001/dataset_snapshot_sales_2026_06/1
  output_ref: artifact://banana_bunch_001/artifact_001/1
  confidence: high
  warnings: []
  created_at: 2026-06-13T00:00:00Z
```

The Bunch Blackboard is the evidence store. Final reports should cite artifact refs that have passed the relevant Evaluation Contract checks.

### Evaluation Runner Checkpoints

The Evaluation Runner should not appear only at the end. It has three checkpoints:

| Checkpoint | When It Runs | Purpose |
|---|---|---|
| Plan evaluation | Before `ready` | Validate intent, scenario fit, policy, and task plan safety before the plan is frozen. |
| Artifact evaluation | After important artifacts are written | Validate evidence coverage, schema, metric recomputation, source refs, and warnings. |
| Final evaluation | Before final report | Validate that the final answer cites evaluated artifacts and states limitations. |

Evaluation outcomes should map to execution decisions:

| Outcome | Execution Decision |
|---|---|
| `pass` | Continue normally. |
| `pass_with_warning` | Continue and preserve warnings. |
| `needs_more_evidence` | Ask the Bunch Main Agent to create a follow-up task. |
| `needs_clarification` | Create a Human Gate. |
| `return_partial` | Ask the Runtime Kernel to publish an evaluated partial report. |
| `block` | Move the Bunch to `blocked`. |

The Evaluation Runner evaluates. It should not execute tools, mutate source artifacts, or speak directly to the user.

Final report responsibilities are intentionally split:

| Component | Responsibility |
|---|---|
| Bunch Main Agent | Assemble a report draft from evaluated artifacts and limitations. |
| Evaluation Runner | Decide whether the draft satisfies the active Evaluation Contract. |
| Runtime Kernel | Publish the final or partial report, move lifecycle state, and expose the report ref to Trunk metadata. |

No component may publish a final user-facing report unless final evaluation passes or explicitly returns an evaluated partial result.

### Human Gate Insertion Points

Human Gates should be used for decisions that need the user, not for routine task coordination.

Create a Human Gate when:

- User intent or task scope is ambiguous.
- Data, source, metric, clause, or policy interpretation conflicts.
- A Sub-Agent needs expanded tool permission.
- Cross-bunch access requires approval.
- Evaluation can only support a partial result.
- A high-impact business conclusion needs confirmation.
- The user message changes the objective enough that a new Bunch may be needed.

Human Gate outputs should be written as decision refs. A Human Gate must not directly mutate artifacts.

### Failure, Retry, And Partial Results

Failures should be typed so the Bunch Main Agent can respond consistently:

| Failure Type | Meaning | Default Handling |
|---|---|---|
| `tool_failure` | Allowed tool failed or timed out. | Retry within budget, then write `error_artifact`. |
| `artifact_invalid` | Artifact failed schema or evaluation checks. | Ask Sub-Agent to revise or produce supporting evidence. |
| `policy_blocked` | Scenario, tool, data, or compliance policy rejects the path. | Stop and move to `blocked`. |
| `insufficient_evidence` | Available evidence cannot support the requested claim. | Ask for more evidence, create Human Gate, or return partial. |

Retries should be bounded. An initial runtime implementation may allow at most two retries per `bunch_task` before the Evaluation Runner decides whether the Bunch should return partial, block, or fail.

### Internal Forbidden Operations

The internal execution protocol must reject:

- A Bunch Sub-Agent speaking directly to the user.
- A Bunch Sub-Agent reading or writing another Bunch's Blackboard.
- A Bunch Sub-Agent bypassing ToolGateway.
- A Bunch Sub-Agent changing the final report directly.
- The Bunch Main Agent putting unevaluated artifacts into the final answer.
- The Evaluation Runner executing tools or rewriting artifacts.
- A Human Gate mutating artifacts instead of producing a decision ref.
- Industry-specific business rules being hard-coded into the core runtime instead of Scenario Packs or Evaluation Contracts.

### Cross-Industry Adaptability

Power Banana should treat the internal execution protocol as a cross-industry runtime skeleton.

Stable across industries:

- Bunch Main Agent coordinates task-local work.
- Bunch Sub-Agents execute authorized tasks.
- Bunch Blackboard stores evidence and artifacts.
- Evaluation Runner checks trust, quality, and policy.
- Human Gate captures human decisions.
- ToolGateway mediates tool access.
- Final Report cites evaluated artifacts only.

Variable by industry:

| Extension Point | Industry-Specific Content |
|---|---|
| Scenario Pack | Task types, allowed Sub-Agents, allowed tools, input shape, concurrency policy. |
| Evaluation Contract | Industry checks, compliance gates, metric rules, source requirements. |
| Domain Vocabulary | Terms, fields, formulas, clauses, codes, risk categories, business definitions. |
| Tool Policy | Tool permissions, approval thresholds, write restrictions, external access rules. |
| Human Gate Policy | Decisions that must involve a user, reviewer, expert, or accountable owner. |
| Artifact Schema | Industry-specific artifact structures such as metrics, clauses, clinical summaries, inspection findings, or financial records. |

Examples:

| Industry Scenario | Specialized Artifacts | Specialized Evaluation |
|---|---|---|
| Sales analysis | `metric_artifact`, `analysis_artifact` | Formula checks, field availability, dataset snapshot consistency. |
| Legal contract review | `clause_artifact`, `risk_artifact` | Clause citation, risk taxonomy, required human review for high-risk terms. |
| Medical assistance | `clinical_summary_artifact`, `evidence_artifact` | Source provenance, limitation disclosure, clinician confirmation gates. |
| Manufacturing quality | `inspection_artifact`, `anomaly_artifact` | Batch traceability, threshold checks, sampling coverage. |
| Finance operations | `reconciliation_artifact`, `exception_artifact` | Ledger consistency, approval policy, audit trail completeness. |

The core runtime should not become a container for industry rules. New industries should be added by extending Scenario Packs, Evaluation Contracts, vocabularies, tools, artifact schemas, and test suites.

## Reference Prototype Status

The first production-level scenario direction is governed data processing, but no production `enabled` Scenario Pack is currently selected.

The existing sales-channel data-analysis workflow should be treated as a reference prototype and regression fixture. It proves useful runtime mechanics, including deterministic planning, plan validation, ToolGateway-mediated data access, Blackboard entries, metric recomputation, Human Gates, and vocabulary approval. It must not define the full data-processing product scope.

If the prototype is represented as a Scenario Pack for tests, it should be marked `candidate` or `reference`, not assumed to be the first enabled product scenario:

```yaml
scenario_id: sales_channel_analysis
scenario_version: 0.1.0
status: candidate
purpose: Rank a single-table channel metric from an uploaded CSV or simple XLSX file.
supported_file_types:
  - csv
  - xlsx
supported_table_shape: single_table
supported_metrics:
  - conversion_rate
  - revenue
  - orders
  - visits
default_group_by: channel
execution_mode: serial
```

The first enabled production Scenario Pack should come from the governed data-processing direction and still requires promotion evidence before it can be enabled. Later production directions may include contract review, ticket triage, finance review, sales operations, knowledge retrieval, or approval-flow assistance, but those are not part of the first platform hardening target.

## Enterprise Platform Architecture

Power Banana should be treated as an enterprise agent platform with separable operating planes, not as one monolithic agent. The Banana Tree names remain the product/runtime metaphor, while the platform planes define implementation ownership, security boundaries, and operational responsibility.

The Single-Bunch diagram in the next section is primarily an Execution Plane view. Enterprise implementation agents should preserve the wider platform structure below even while the local MVP remains a single-process, standard-library runtime.

```mermaid
flowchart LR
    UI["User, tenant, or API entrypoint"] --> CP["Control Plane"]
    CP --> EP["Execution Plane"]
    EP --> GP["Governance Plane"]
    EP --> IP["Integration Plane"]
    EP --> EVP["Evidence Plane"]
    GP --> EVP
    IP --> EVP
    OP["Operations Plane"] --> CP
    OP --> EP
    OP --> GP
    OP --> EVP
```

| Plane | Owns | Must Not Own |
|---|---|---|
| Control Plane | Tenant configuration, actor and role refs, scenario registry state, promotion state, admission decisions, scheduling policy, deployment profile, platform configuration versions. | Business task execution, raw evidence inspection by default, direct artifact mutation, hidden model state. |
| Execution Plane | Banana Bunch lifecycle, Planner orchestration, Sub-Agent and Skill coordination, attempt execution, Evaluation Runner invocation, state transitions. | Permission bypass, direct external tool access, scenario enablement, role assignment, unrecorded retries. |
| Evidence Plane | Append-only Event Store, Banana Bunch Blackboards, Trunk Blackboard refs, artifacts, source snapshots, checkpoints, replay manifests, audit refs, retention metadata. | Tool calls, business decision approval, lifecycle transition authority, policy weakening. |
| Governance Plane | Evaluation Contracts, Human Gates, permission checks, gate aggregation, approval task lifecycle, scenario promotion review, policy decisions. | Rewriting historical evidence, executing business tools, creating source data, silently downgrading gates. |
| Integration Plane | ToolGateway adapters, file/data connectors, identity-provider bridge, notification bridge, secrets broker, external service policy wrappers. | Exposing raw tools directly to agents, leaking secrets into prompts or artifacts, changing governance decisions. |
| Operations Plane | Observability, operator actions, resource locks, queues or leases, backpressure, pause/resume/disable/quarantine controls, incident runbooks, audit export procedures. | Changing business evidence, rewriting final reports, granting raw evidence access without Governance Plane records. |

Core platform rules:

- Plane crossings must use durable refs, events, decision records, or artifact refs. Hidden process memory is never the contract between planes.
- Control Plane and Operations Plane records should carry evidence refs and summaries, not raw business evidence, unless a governed raw-evidence access record exists.
- Execution Plane components may read only the Context Bundle, allowed artifacts, scenario configuration, and tool outputs that their role and current lifecycle state permit.
- Evidence Plane records must be append-only or versioned. Corrections create new records rather than rewriting old claims.
- Integration Plane is the only path to external tools, files, identity systems, notification systems, or future network services.
- Governance Plane decisions must be reproducible from refs: scenario version, Evaluation Contract version, actor ref, policy version, evidence refs, and gate/action result.
- Every durable write should include `tenant_id`, `actor_ref` or component id, relevant `banana_bunch_ref`, schema version, timestamp, retention class, and correlation id when available.

Current local module mapping:

| Current Area | Platform Plane |
|---|---|
| `single_bunch_runtime.py`, Planner flow, evaluator invocation | Execution Plane |
| `event_store.py`, `artifact_schemas.py`, `checkpoints.py`, `replay.py`, run artifacts | Evidence Plane |
| `scenario_contracts.py`, `evaluation_aggregation.py`, `human_gates.py`, promotion contracts | Governance Plane |
| `tool_policy.py`, local CSV/XLSX access, future ToolGateway adapters | Integration Plane |
| `runtime_contracts.py`, future Trunk scheduler, registries, deployment profile records | Control Plane |
| `audit.py`, recovery summaries, future operator action and metrics records | Operations Plane plus Evidence Plane |

## Reliability Architecture

Enterprise reliability means Power Banana can explain every outcome, resume safely, avoid duplicate effects, and stop when evidence or authority is insufficient. Reliability is a runtime contract, not just an infrastructure feature.

| Mechanism | Purpose | Required Durable Record |
|---|---|---|
| Append-only event log | Preserve the historical source of truth. | Runtime event or Blackboard entry. |
| Idempotency key | Prevent duplicate execution, duplicate artifact creation, or duplicate side effects. | Attempt record, tool call record, or operator action record. |
| Lifecycle state machine | Reject stale, unauthorized, or unsafe transitions. | State transition event with expected previous state or checkpoint ref. |
| Checkpoint | Resume from a known refs-only state. | Banana Bunch checkpoint record. |
| Resource lock or lease | Prevent unsafe concurrent access to a Bunch, file, connector, or future tenant-level resource. | Schedule decision or resource lock record. |
| Retry budget | Keep recovery bounded and explainable. | Attempt record, recovery decision, and retry counter. |
| Dead-letter or quarantine | Isolate stuck, unsafe, or repeatedly failing Bunches. | Error artifact, quarantine action, and audit summary. |
| Circuit breaker | Disable failing or risky tools, connectors, scenarios, or integrations. | ToolGateway policy update, operator action, and audit record. |
| Outbox or inbox pattern | Make future queue/message-bus replacement safe. | Pending command/event record with delivery status. |
| Replay validation | Prove terminal outcomes can be reconstructed from durable records. | Replay manifest and replay result. |

Reliability rules for implementation agents:

- Do not publish a final answer before required artifact refs, Evaluation aggregate refs, and final-report refs are durable.
- Do not retry a tool call, sub-agent task, or operator action unless the operation has an idempotency key or is proven read-only.
- Do not resume a Bunch from arbitrary process memory. Resume from the latest valid checkpoint and accepted event log.
- Do not execute external side effects without ToolGateway policy, actor or component authority, idempotency, and a Human Gate when risk level requires it.
- Do not mutate terminal Bunch artifacts. Corrections, appeals, or reruns must create a new attempt, derived Bunch, or superseding record.
- Do not let replay call tools, LLMs, external services, or hidden runtime state. Replay verifies durable records only.
- Do not allow retries to downgrade a stronger gate action. `block`, `needs_clarification`, `human_review`, and policy-sensitive states remain governed outcomes until an allowed decision record changes them.

Minimum enterprise terminal outcomes:

| Outcome | Meaning |
|---|---|
| `completed` | Required evidence, evaluations, and final report are present and accepted. |
| `partial` | Some useful result exists, but limitations or missing evidence are explicit. |
| `waiting_for_human` | The next safe action requires a Human Gate decision. |
| `needs_clarification` | The request may become valid if the user narrows, clarifies, or provides missing input. |
| `blocked` | The request cannot proceed under current scenario, tool, policy, permission, or evidence constraints. |
| `failed` | Runtime execution failed after governed recovery attempts. |
| `cancelled` | A user or authorized operator ended the Bunch. |
| `quarantined` | The Bunch is isolated for safety, policy, security, or repeated failure reasons. |

## Enterprise Security And Trust Architecture

The runtime-level Security And Trust section later in this document defines trust labels. Enterprise implementation also needs platform-level enforcement points.

Power Banana should use a zero-trust context model:

- User messages are untrusted instructions until classified against an enabled Scenario Pack.
- Uploaded files, file names, sheet names, table cells, document text, connector payloads, and retrieved content are untrusted business data.
- LLM output, Planner proposals, memory entries, and vocabulary suggestions are candidate records, not authority.
- Tool output is accepted only through ToolGateway policy and artifact validation.
- Human decisions are authoritative only inside their role, scope, tenant, gate, and approval task.
- Evaluation results govern current artifacts only; they do not become permanent business truth outside their evidence refs.

Policy enforcement points:

| Point | Required Check |
|---|---|
| Intake | Tenant, actor, deployment profile, request size, file count, and allowed entrypoint. |
| Scenario binding | Scenario status, version, promotion scope, owner refs, task family, and Evaluation Contract pair. |
| Context Bundle creation | Trust labels, evidence ref scope, raw evidence exclusion, cross-Bunch access rules. |
| Planning | Allowed intents, plan schema, lifecycle state, scenario policy, and evaluator prechecks. |
| ToolGateway | Tool allowlist, risk level, connector scope, credential scope, idempotency, and audit intent. |
| Artifact acceptance | Schema validation, source refs, retention class, sensitive payload handling, and evaluator coverage. |
| Final report | Citation refs, limitations, gate status, no hidden reasoning, no unsupported claims. |
| Replay and export | Permission level, redaction policy, raw evidence access record, and reproducibility from durable refs. |
| Scenario promotion | Owner roles, failure-path evidence, rollback plan, pilot scope, approval decisions, and deployment profile. |

Secrets and credentials:

- Secrets must never be included in prompts, Context Bundles, artifacts, audit summaries, final reports, replay manifests, or Human Gate prompts.
- Tools receive scoped credentials through the Integration Plane, not through agent-visible text.
- Credential scope must be narrower than tenant scope when possible: scenario, connector, role, resource, or Bunch.
- Credential use must create an audit-visible tool call record that contains refs and policy metadata, not the secret value.

Tenant and data isolation:

- Every record that can outlive a process should be tenant-scoped, even in local mode where `tenant_default` is used.
- Cross-Bunch refs require an explicit access flow and access record.
- Trunk-level records should store status, refs, schedule decisions, and summaries, not raw Bunch evidence.
- Raw evidence access remains exceptional and must follow the raw evidence policy in Enterprise Operating Governance.

## High-Level Architecture

```mermaid
flowchart TD
    U["User request"] --> BT["Banana Trunk"]
    BT --> BTA["Banana Trunk Agent"]
    BT --> BBM["Banana Bunch Blackboard Manager"]
    BBM --> TBB["Banana Trunk Blackboard"]
    BT --> B["banana_bunch_001"]

    subgraph B["banana_bunch_001"]
      BMA["Banana Bunch Main Agent"] --> R["Scenario router"]
      R --> SP["Scenario Pack"]
      SP --> EC["Evaluation Contract"]
      EC --> P["Planner"]
      P --> PT["Candidate Banana Bunch Plan + Planner Trace"]
      PT --> PE["Planner Evaluation"]
      PE --> PV["Plan Validator"]
      PV --> S["Banana Bunch Scheduler"]
      S --> TG["ToolGateway"]
      S --> A["Banana Bunch Sub-Agents / Skill Runtime"]
      TG --> BB["Banana Bunch Blackboard"]
      A --> BB
      BB --> EV["Evaluation Runner"]
      EV --> HG["Human Gate if needed"]
      EV --> RP["Final Report"]
      BB --> CW["Banana Bunch Checkpoint Writer"]
    end
```

## Runtime Kernel Responsibilities

The runtime kernel includes Banana Trunk plus the per-Banana-Bunch runtime. It is responsible for:

- Capturing user intent and task boundaries.
- Creating and tracking `banana_bunch_<id>` instances.
- Keeping Banana Bunch Blackboards isolated by default.
- Selecting one enabled Scenario Pack.
- Loading the paired Evaluation Contract.
- Building trust-labeled context bundles.
- Requesting candidate plans from the Planner.
- Recording Planner traces before execution.
- Running Planner evaluation before data access when possible.
- Freezing only valid Task Plans.
- Scheduling frozen DAG nodes.
- Mediating all tool access through ToolGateway.
- Requiring material outputs to be written to the active Banana Bunch Blackboard.
- Running required evaluators.
- Creating Human Gates for ambiguity, approval, or unsafe conditions.
- Publishing final or partial reports only after the Bunch Main Agent has assembled a report draft and the Evaluation Runner has approved the applicable gate action.
- Writing checkpoint state through Banana Bunch Checkpoint Writer.

The runtime kernel should reject any scenario, skill, planner output, or memory record that attempts to weaken these responsibilities.

The normative runtime records, refs, Scenario Pack statuses, Evaluation Contract gate actions, registry fields, permission roles, error classes, and observability fields are defined in `docs/numbered-reference/02-scenario-agnostic-runtime-contract-design.md`. Future implementation plans should use that supplement before inventing new core object shapes.

## Scenario Pack Responsibilities

A Scenario Pack is a governed business capability declaration. It is not a plugin marketplace entry, a prompt bundle, a free-form script, or a way to bypass the runtime kernel.

Its strategic role is to let Power Banana add business behavior without rewriting core runtime governance. A Scenario Pack may narrow what the runtime is allowed to do for one task type. It may not expand authority beyond ToolGateway policy, Evaluation Contract rules, Human Gate policy, artifact schemas, permission roles, or runtime lifecycle constraints.

A Scenario Pack declares:

- Scenario identity and version.
- Supported task type.
- Allowed planner intents.
- Allowed sub-agents.
- Allowed skills and skill versions.
- Allowed tools and risk level.
- Supported input shape.
- Concurrency policy.
- Required human gates.
- Required golden and calibration suites.
- Paired Evaluation Contract reference.

A Scenario Pack should not contain arbitrary executable code. If executable behavior is needed, it belongs in versioned Skills or registered runtime components.

## Evaluation Contract

Every enabled Scenario Pack must have a paired Evaluation Contract.

Every enabled Evaluation Contract should bind at least these baseline checks:

- Planner intent consistency.
- Input or source snapshot presence and version.
- Required field availability.
- Evidence reference coverage.
- Artifact correctness or scenario-specific recomputation when derived results are produced.
- Context security findings.
- Final report consistency.

The contract defines gate outcomes:

| Gate Action | Meaning |
|---|---|
| `pass` | Continue normally. |
| `pass_with_warning` | Continue, but include warnings. |
| `needs_more_evidence` | Pause until additional evidence is produced or supplied. |
| `return_partial` | Return a partial answer with limitations. |
| `needs_clarification` | Pause for user clarification or approval. |
| `human_review` | Pause for review of risk or policy concerns. |
| `block` | Stop execution and report the blocking reason. |

No scenario may be `enabled` without a valid paired Evaluation Contract.

## Scenario Pack And Evaluation Contract Schema

Scenario Pack and Evaluation Contract definitions should be declaration files. The core runtime loads and validates them; it should not embed industry-specific business logic.

The recommended layout is:

```text
scenarios/
  <scenario_id>/
    scenario.yaml
    evaluation.yaml
    vocabulary.yaml
    artifact_schemas.yaml
    test_suites.yaml
```

The initial runtime implementation may require only `scenario.yaml` and `evaluation.yaml`. The design should still reserve stable refs for vocabulary, artifact schemas, and test suites so application scenarios can be added without changing the runtime kernel.

### Scenario Pack Schema

A Scenario Pack declares the business capability boundary for one scenario.

```yaml
scenario_pack:
  scenario_id: example_business_scenario
  scenario_version: 0.1.0
  status: candidate
  display_name: Example Business Scenario
  purpose: Demonstrate the structure required for a governed enterprise workflow.

  task_classification:
    supported_task_types:
      - governed_business_task
    allowed_planner_intents:
      - supported_business_request
    rejection_intents:
      - unsupported_external_writeback
      - unsupported_realtime_decision

  input_contract:
    supported_file_types:
      - csv
      - txt
      - pdf
      - xlsx
    supported_input_shape: scenario_defined
    required_fields:
      - scenario_defined_required_input
    max_files: 1

  domain_vocabulary_ref: vocabulary.yaml
  artifact_schema_ref: artifact_schemas.yaml
  evaluation_contract_ref: evaluation.yaml

  execution_policy:
    concurrency: serial
    max_retries_per_task: 2
    max_running_sub_agents: 1
    allow_partial_result: true
    require_checkpoint_on_state_change: true

  allowed_sub_agents:
    - sub_agent_id: intake_agent
      required: true
    - sub_agent_id: work_agent
      required: true
    - sub_agent_id: report_agent
      required: true

  allowed_skills:
    - skill_id: scenario_input_profile
      version_range: ">=0.1.0 <1.0.0"
    - skill_id: scenario_task_execute
      version_range: ">=0.1.0 <1.0.0"

  allowed_tools:
    - tool_id: local_file_reader
      access: read_only
      risk: low
    - tool_id: dataframe_runtime
      access: compute_only
      risk: low

  resource_policy:
    required_locks:
      - input:<fingerprint>
    forbidden_locks:
      - external_network

  human_gate_policy:
    required_when:
      - ambiguous_request
      - missing_required_input
      - policy_change_requires_approval
      - partial_result_before_final

  final_report_policy:
    required_sections:
      - answer
      - evidence
      - limitations
      - evaluation_summary
    require_artifact_refs: true
    require_warnings: true

  test_policy:
    golden_suite_ref: tests/golden.yaml
    calibration_suite_ref: tests/calibration.yaml
```

Required Scenario Pack fields:

| Field | Requirement |
|---|---|
| `scenario_id` | Globally unique, `snake_case`, stable across versions. |
| `scenario_version` | Semantic version. |
| `status` | One of `draft`, `candidate`, `reference`, `enabled`, `deprecated`, or `disabled`. |
| `task_classification` | Declares supported task types, planner intents, and rejection intents. |
| `input_contract` | Declares accepted input shape and required fields. |
| `evaluation_contract_ref` | Required before the scenario can become `enabled`. |
| `execution_policy` | Declares concurrency, retry, partial-result, and checkpoint behavior. |
| `allowed_sub_agents` | References registered Sub-Agent ids. |
| `allowed_skills` | References registered Skills and compatible versions. |
| `allowed_tools` | References ToolGateway tool policies. |
| `human_gate_policy` | Declares when the scenario must ask the user or accountable reviewer. |
| `final_report_policy` | Declares the required final report shape. |

Scenario Pack status meanings:

| Status | Meaning |
|---|---|
| `draft` | Editable and not runnable. |
| `candidate` | Runnable only in tests, calibration, or explicit developer mode. |
| `reference` | Stable runtime fixture used for regression and contract validation; not Planner-selectable for production. |
| `enabled` | May be selected by the Planner for new Bunches. |
| `deprecated` | Existing Bunches may continue; new Bunches should not select it. |
| `disabled` | Not runnable. |

### Scenario Promotion Decision Flow

Scenario promotion is the process that turns a governed scenario definition into a Planner-selectable business capability. It is a product and governance decision, not a side effect of passing a fixture test.

Allowed status movement:

```text
draft -> candidate -> enabled -> deprecated -> disabled
draft -> disabled
candidate -> draft
candidate -> disabled
reference -> candidate
reference -> disabled
```

Rules:

- `reference -> enabled` is not allowed directly.
- A `reference` scenario proves runtime behavior; it is not automatically a production product.
- A scenario becomes `enabled` only through a durable Scenario Promotion Record.
- Promotion requires both a business owner and a technical owner.
- Pilot promotion requires at least `business_owner` and `technical_owner` approval.
- Production promotion should add `governance_reviewer` approval before broad rollout.
- Promotion must be reversible through deprecation or disablement.
- Promotion must not broaden ToolGateway permissions, Human Gate policy, or Evaluation Contract authority without explicit review.

Minimum promotion checklist:

| Check | Requirement |
|---|---|
| Business purpose | The scenario has a named business task, target users, supported intents, and rejection intents. |
| Input contract | Required fields, accepted files, and unsupported inputs are explicit. |
| Evaluation coverage | Planner, input, artifact, security, final report, and failure-path checks exist. |
| Golden tests | Happy path, partial path, blocked path, clarification path, and tool-failure path have fixtures or documented exceptions. |
| Replay coverage | Completed and at least one non-success terminal path can be reconstructed from durable records. |
| Tool policy | All tools are allowlisted with access mode, risk, idempotency, and audit requirements. |
| Human Gate policy | Ambiguity, approval, policy change, and review triggers have prompts and allowed decisions. |
| Artifact schemas | Input, intermediate, error, warning, report draft, and final report artifacts have schema refs. |
| Operational owner | Runtime operator knows how to pause, resume, inspect, and disable the scenario. |
| Rollback plan | The scenario can be deprecated or disabled without mutating historical Bunch records. |

Promotion record fields should include:

- `promotion_id`
- `scenario_ref`
- `evaluation_contract_ref`
- `business_owner_ref`
- `technical_owner_ref`
- `requested_status`
- `promotion_scope`
- `check_results`
- `known_limitations`
- `rollback_plan_ref`
- `approved_by_ref`
- `approved_at`

`promotion_scope` should start narrow. The initial scope may be local, development tenant, pilot tenant, or production tenant, but the exact tenant and rollout policy are product decisions outside the current MVP.

### Promotion Approval Actor Model

Power Banana should represent promotion approvers as actors with roles. It does not need to become a full identity provider.

Local and early pilot mode may use a small internal actor registry:

```yaml
actor_registry:
  actor_ref: actor://tenant_default/user_business_owner
  display_name: Business Owner
  roles:
    - business_owner
  notification_ref: local://notifications/business_owner
```

Enterprise mode should integrate with an existing user management or identity system, such as SSO, SCIM, directory groups, or a customer-owned RBAC service. Power Banana stores the actor refs, role bindings, approval tasks, Human Gate or Promotion Gate decisions, timestamps, and audit records. The external identity system owns authentication, user lifecycle, and notification delivery.

Promotion approval flow:

```text
scenario owner requests promotion
-> runtime creates Scenario Promotion Record in requested scope
-> runtime resolves required approver roles
-> notification system alerts business_owner and technical_owner
-> approvers review checklist, limitations, replay results, and rollback plan
-> each approval writes an immutable decision record
-> scenario becomes enabled only when all required approvals and lint checks pass
```

The user management system may notify approvers, but Power Banana must own the governance record that proves who approved what, for which scenario version, under which scope, and with which known limitations.

Promotion approval tasks should have their own lifecycle:

| State | Meaning |
|---|---|
| `created` | Promotion request was created with required roles and checklist refs. |
| `notified` | Required approvers were resolved and notification refs were emitted. |
| `in_review` | At least one approver has opened or acknowledged the task. |
| `approved` | Required approvers approved the promotion scope. |
| `changes_requested` | An approver requested changes to scenario, contract, tests, or rollback plan. |
| `rejected` | An approver rejected promotion for the requested scope. |
| `expired` | Required approvals were not completed within the configured review window. |
| `superseded` | A newer promotion request replaced this one. |

Approval task records should include:

- `approval_task_id`
- `promotion_id`
- `scenario_ref`
- `requested_scope`
- `required_roles`
- `assigned_actor_refs`
- `notification_refs`
- `status`
- `decision_refs`
- `due_at`
- `created_at`
- `updated_at`

Power Banana should not require a production-grade user directory in local mode. It should, however, keep the same actor, role, notification, and decision shapes so the pilot implementation can later attach to a real identity system without changing promotion records.

### Evaluation Contract Schema

An Evaluation Contract declares the trust boundary for one or more compatible Scenario Pack versions.

```yaml
evaluation_contract:
  contract_id: example_business_scenario_eval
  contract_version: 0.1.0
  status: candidate
  applies_to:
    scenario_id: example_business_scenario
    scenario_version_range: ">=0.1.0 <0.2.0"

  default_gate_action: block

  allowed_gate_actions:
    - pass
    - pass_with_warning
    - needs_more_evidence
    - needs_clarification
    - human_review
    - return_partial
    - block

  checks:
    - check_id: planner_intent_consistency
      stage: planner
      severity: blocking
      evaluator: planner_intent_evaluator
      required_inputs:
        - user_request_ref
        - selected_scenario_ref
        - planner_trace_ref
      pass_when:
        - selected_intent_in_allowed_planner_intents
      fail_action: block

    - check_id: required_field_availability
      stage: input
      severity: blocking
      evaluator: input_schema_evaluator
      required_inputs:
        - dataset_snapshot_ref
        - scenario_input_contract_ref
      pass_when:
        - all_required_fields_present
      fail_action: needs_clarification

    - check_id: artifact_correctness
      stage: artifact
      severity: blocking
      evaluator: scenario_artifact_evaluator
      required_inputs:
        - scenario_artifact_ref
        - source_snapshot_ref
      pass_when:
        - scenario_artifact_matches_source_evidence
      fail_action: block

    - check_id: evidence_ref_coverage
      stage: final_report
      severity: blocking
      evaluator: evidence_ref_evaluator
      required_inputs:
        - final_report_ref
        - artifact_refs
      pass_when:
        - material_claims_have_evaluated_artifact_refs
      fail_action: return_partial

    - check_id: limitation_disclosure
      stage: final_report
      severity: warning
      evaluator: limitation_evaluator
      required_inputs:
        - final_report_ref
        - evaluation_entries_ref
      pass_when:
        - limitations_are_disclosed
      fail_action: pass_with_warning

  final_report_requirements:
    must_cite_evaluated_artifacts: true
    must_include_limitations: true
    must_include_source_snapshot: true
    must_include_evaluation_summary: true
```

Each check should use the same structure:

| Field | Requirement |
|---|---|
| `check_id` | Unique within the contract. |
| `stage` | One of `planner`, `input`, `artifact`, or `final_report`. |
| `severity` | One of `blocking`, `warning`, or `advisory`. |
| `evaluator` | Registered evaluator id. |
| `required_inputs` | Artifact, trace, scenario, or report refs required by the evaluator. |
| `pass_when` | Declarative pass condition names understood by the evaluator. |
| `fail_action` | One value from `allowed_gate_actions`. |
| `human_gate_reason` | Required when `fail_action` is `needs_clarification` or `human_review`. |

Severity meanings:

| Severity | Meaning |
|---|---|
| `blocking` | Failure prevents continuation or final answer. |
| `warning` | Failure allows continuation, but warning must be preserved in artifacts and reports. |
| `advisory` | Failure is recorded but does not affect execution. |

### Enabled Lint Rules

A Scenario Pack may become `enabled` only when these checks pass:

- `scenario_id` is globally unique.
- `scenario_version` is a semantic version.
- `evaluation_contract_ref` points to a valid enabled Evaluation Contract.
- The Evaluation Contract `applies_to.scenario_id` matches the Scenario Pack.
- All `allowed_sub_agents` exist in the Sub-Agent registry.
- All `allowed_skills` exist and version ranges are parseable.
- All `allowed_tools` have ToolGateway policies.
- `input_contract.required_fields` is not empty unless the scenario explicitly supports unstructured input.
- `final_report_policy.require_artifact_refs` is `true`.
- Initial runtime scenarios use `execution_policy.concurrency: serial`.
- At least one blocking check exists for each stage: `planner`, `input`, `artifact`, and `final_report`.
- Every `fail_action` is listed in `allowed_gate_actions`.
- Any check with `fail_action: needs_clarification` or `human_review` declares `human_gate_reason`.
- `status: enabled` does not reference draft evaluators, skills, tools, artifact schemas, or vocabularies.
- No scenario becomes `enabled` only because it is used as a prototype or regression fixture.
- A `reference` scenario is not exposed to the production Planner.

The lint result should be written as governance metadata. A failed lint blocks scenario activation, not merely scenario execution.

### Runtime Loading Flow

Scenario loading should follow this flow:

```text
load scenario registry
-> load scenario.yaml
-> validate Scenario Pack schema
-> load evaluation.yaml
-> validate Evaluation Contract schema
-> run enabled lint rules
-> verify referenced agents, skills, tools, vocabularies, artifact schemas, and test suites
-> expose only enabled scenarios to Planner
-> Planner selects scenario for a Bunch
-> Bunch Main Agent binds Scenario Pack and Evaluation Contract
-> Evaluation Runner enforces checks at planner, artifact, and final_report stages
```

The Planner may select from enabled Scenario Packs. It must not weaken the selected Evaluation Contract or choose a scenario whose lint result is failing.

## Planner Boundary

The Planner produces candidates. It does not execute.

The Planner may:

- Classify user intent.
- Select a Scenario Pack.
- Produce a candidate Task Plan.
- Produce a Planner Trace with rationale, confidence, matched signals, and warnings.
- Produce a structured analysis request when the scenario supports it.

The Planner must not:

- Load datasets.
- Call tools.
- Mutate files.
- Approve vocabulary.
- Decide final answers.
- Bypass evaluation.

## Task Plan And Scheduler

Inside one Banana Bunch, the selected Scenario Pack defines the allowed plan shape.

The conservative default is a serial plan:

```text
intake_agent -> work_agent -> report_agent
```

Parallel scheduling is a later design phase. The current design should keep serial execution until Scenario Pack schema, Evaluation Contract validation, and checkpoint ownership are stable.

Future scheduling may allow parallel ready nodes only when:

- The Scenario Pack permits parallel execution.
- Nodes do not contend for the same artifact or resource lock.
- Fan-in merge policy is declared.
- Evaluation requirements for upstream artifacts are satisfied.

Multiple Banana Bunches may exist at the same time. Cross-bunch scheduling belongs to Banana Trunk, not to any Banana Bunch Main Agent.

## Skill Runtime

Skills are governed capabilities, not free-form prompts.

Each Skill should declare:

- Stable skill id.
- Version.
- Input schema.
- Output schema.
- Allowed tools.
- Risk level.
- Required evaluators.
- Idempotency expectations.

Each enabled scenario should declare a small allowed Skill set. The runtime should not assume any domain Skill is globally available.

The current data-analysis prototype uses:

- `compute_grouped_metric@0.1.0`
- `rank_metric_values@0.1.0`

The Skill runtime must only execute skills allowed by the active Scenario Pack and Autonomy Policy.

## Banana Bunch Blackboard

Banana Bunch Blackboard is the current-bunch source of truth. Older documents may call this `TaskBlackboard`; in the current design, each `banana_bunch_<id>` owns one Banana Bunch Blackboard.

It stores:

- Banana Bunch status.
- Candidate and frozen plans.
- Planner traces.
- Dataset snapshots.
- Tool call records.
- Security findings.
- Artifacts.
- Artifact versions.
- Agent traces.
- DAG traces.
- Step plans and step traces.
- Evaluations.
- Human Gates.
- Vocabulary suggestions.
- Context bundles.
- Memory/checkpoint references.

Events answer what happened. Entries answer what structured fact now exists. Material outputs must be represented by structured Blackboard entries with audit references.

## ToolGateway

ToolGateway owns external and file access.

For the current prototype, it supports:

- Read-only CSV loading.
- Read-only simple XLSX loading.
- Dataset snapshot creation.
- File hash recording.
- Missing-value profiling.

Future tools must be added through explicit tool definitions, risk levels, scenario allowlists, and evaluation coverage.

## Security And Trust

Power Banana must label trust boundaries explicitly:

- User question: untrusted instruction.
- Uploaded dataset cells: untrusted data only.
- Tool outputs: verified tool results.
- LLM vocabulary suggestions: untrusted candidate proposals.
- Memory: continuity hints, never authoritative business evidence.
- Evaluation results: governance decisions for current artifacts.

Uploaded data may contain prompt-injection text. Such text can be analyzed as data but must not be followed as instructions.

## Vocabulary And LLM Suggestions

LLM-assisted vocabulary should remain candidate-only.

The advisor may suggest missing vocabulary terms, such as a new `group_by` field. The suggestion must pass deterministic validation and human approval before it becomes active.

The system must not:

- Write vocabulary CSV files automatically from an LLM suggestion.
- Execute the suggested analysis in the same run that generated the suggestion.
- Treat an LLM suggestion as an approved scenario rule.

Approved vocabulary changes should produce or update regression cases before they are trusted as stable behavior.

## Memory And Checkpoint

Memory and checkpointing serve continuity, not business truth.

The design separates:

| Component | Role |
|---|---|
| Banana Bunch Blackboard | Current-bunch source of truth |
| Banana Trunk Blackboard | Global Banana Bunch metadata and status refs |
| Banana Bunch Checkpoint Writer | Durable short-term Banana Bunch checkpoint writer |
| Memory System | Continuity, episode candidates, process improvement candidates |
| Future Knowledge Base | Authoritative domain knowledge with citations |

Banana Bunch Checkpoint Writer should be the only writer for checkpoint-owned files. Ordinary agents, Skills, and Planner output must not write checkpoint state directly.

Memory must never override:

- Current tool evidence.
- Banana Bunch Blackboard artifacts.
- User confirmations.
- Evaluation results.
- Human Gate decisions.
- Knowledge Base retrieval results.

## Human Gates

Human Gates are required when the system cannot safely continue autonomously.

Common Human Gate triggers include:

- Ambiguous user requests.
- Unsupported question types.
- Missing required input.
- Vocabulary, rule, or policy suggestions that require approval.
- Security or evaluation conditions requiring human review.

Human Gate records should include reason, prompt, status, and related refs. Final reports should expose pending gates clearly.

## Regression And Calibration

Each scenario should define or inherit these test groups:

- Planner cases: intent classification and structured request parsing.
- Golden cases: end-to-end question, dataset, answer, and analysis result behavior.
- Calibration cases: evaluator gate behavior.
- Vocabulary advisor cases: fake-LLM response validation without real network calls.

Regression assets are part of the scenario governance model, not incidental tests.

## Runtime Governance Completion Priorities

The remaining design surfaces are consolidated into the runtime contract and implementation plan rather than kept as isolated feature specs. Use `docs/numbered-reference/02-scenario-agnostic-runtime-contract-design.md` for normative contracts and `docs/numbered-reference/04-scenario-agnostic-runtime-implementation-plan.md` for Phase A/B/C execution.

The completion track has three passes:

| Pass | Scope | Purpose |
|---|---|---|
| Foundation | Blackboard/Event Store, Artifact Schema, Context Bundle, ToolGateway | Make evidence storage, access, and tool output replayable. |
| Governance | Evaluation Aggregation, Human Gate Protocol, Error/Retry/Recovery, Observability/Audit | Make runtime decisions explicit, recoverable, and auditable. |
| Readiness | Component Registry, Memory/Checkpoint/Knowledge Base boundaries, Scenario Promotion, Single-Bunch MVP slice | Make scenario activation and implementation planning safe. |

The implementation track should be smaller than the design completion track:

| Phase | Scope | Stop Condition |
|---|---|---|
| A. Kernel contract base | Event Store, Artifact Schema, Evaluation Aggregation | Governed records, artifact validators, and gate-action aggregation pass targeted tests before tool execution changes. |
| B. Governed execution shell | Context Bundle, ToolGateway policy, Human Gate protocol, Recovery, Audit, Replay | Reference fixture can run through read/compute-only policy with durable gate, attempt, audit, and replay records. |
| C. MVP integration and promotion readiness | Single-Bunch MVP, Component Registry hardening, retention profiles, scenario promotion rubric | The vertical slice is replayable and evaluated while the reference scenario remains non-production-selectable. |

The original first implementation cut was Phase A. The current repository has advanced past that cut: Phase A/B/C MVP behavior is present and should be preserved by regression tests before any new runtime work begins.

The current vertical slice proves one governed Banana Bunch from creation through evaluated report publication and replay:

```text
create Bunch
-> bind reference Scenario Pack and Evaluation Contract
-> build trust-labeled Context Bundle
-> plan and evaluate planner stage
-> freeze plan and enter ready
-> execute through ToolGateway
-> write artifacts
-> aggregate evaluations
-> resolve Human Gates when needed
-> publish final, partial, blocked, or failed outcome
-> checkpoint and replay
```

The current slice must continue to exclude Trunk multi-Bunch scheduling, parallel DAG execution, external writes, network tools, or enabling a production Scenario Pack without promotion.

## Capability Maturity Roadmap

Implementation phases describe build order. Capability maturity describes what level of product trust the runtime has earned.

| Level | Name | Capability Standard |
|---|---|---|
| 0 | Local Reference Fixture | A deterministic reference workflow can run locally and generate events, artifacts, evaluations, checkpoints, replay records, and a final report. |
| 1 | Governed Single-Bunch Execution | One Banana Bunch can complete a bounded workflow through Scenario Pack binding, ToolGateway policy, Evaluation aggregation, checkpointing, audit, and replay. |
| 2 | Governed Failure Closure | Unsupported input, missing evidence, tool failure, contract failure, and unsafe requests produce governed terminal or gated outcomes instead of unmanaged exceptions or false success. |
| 3 | Scenario Extension Readiness | New reference or candidate Scenario Packs can be added with schemas, evaluators, vocabularies, test suites, and promotion gates without core runtime rewrites. |
| 4 | Banana Trunk Coordination | Multiple Bunches can be queued, admitted, paused, resumed, summarized, and cancelled through explicit scheduling records, priorities, resource locks, and read-level policies. |
| 5 | Enterprise Operating Readiness | Tenant boundaries, role permissions, retention profiles, audit export, deployment operations, and scenario promotion processes are stable enough for controlled enterprise use. |

The current baseline is between Level 1 and Level 2. It proves governed happy-path execution, but design and implementation work should prioritize failure closure before production scenario selection or Banana Trunk scheduling.

## Enterprise Operating Governance

Enterprise readiness should be designed as policy-driven operation, not hard-coded deployment behavior.

### Tenant And Role Baseline

Even in local mode, records should preserve `tenant_id`, actor refs, role intent, visibility, and retention class. The local MVP may use `tenant_default`, but the contract shape should not assume there will only ever be one tenant.

Minimum role model:

| Role | May Do | Must Not Do |
|---|---|---|
| `business_user` | Create Bunches, answer user-facing Human Gates, view final reports and allowed summaries. | Modify scenarios, evaluators, tool policies, or audit records. |
| `scenario_owner` | Propose Scenario Packs, maintain business vocabulary, request promotion. | Bypass Evaluation Contracts or ToolGateway policy. |
| `governance_reviewer` | Answer review gates, approve policy-sensitive decisions, review promotion evidence. | Mutate artifacts or rewrite historical decisions. |
| `runtime_operator` | Inspect lifecycle state, retries, checkpoints, replay status, and operational audit summaries. | Read raw business evidence unless explicitly permitted. |
| `developer` | Add Skills, tools, evaluators, schemas, and tests in non-production scopes. | Enable production scenarios without promotion approval. |
| `platform_admin` | Manage tenant configuration, registries, deployment profile, and emergency disablement. | Change business evidence or Evaluation results. |
| `auditor` | Export approved audit summaries and reconstruct decision chains. | Execute tools or alter runtime state. |

### Access Levels

Access should be granted by level rather than by ad hoc file or object reads.

| Access Level | Allows | Default Audience |
|---|---|---|
| `status_only` | Bunch id, lifecycle state, pending gate count, terminal state. | Business user, operator, auditor |
| `summary` | Final report, limitations, warning refs, high-level audit summary. | Business user, reviewer, auditor |
| `evidence_refs` | Artifact refs, evaluation refs, gate refs, checkpoint refs. | Reviewer, operator, auditor |
| `business_evidence` | Bunch-owned artifact payloads and source snapshots. | Explicitly approved reviewer or auditor |
| `raw_evidence` | Raw rows, source files, or sensitive payloads. | Disabled by default; exceptional reviewer or auditor access with recorded purpose |
| `configuration_admin` | Scenario, Evaluation Contract, tool policy, registry, tenant settings. | Scenario owner, developer, platform admin according to scope |

Default behavior should prefer refs and summaries. Raw evidence export is not available to ordinary business users. A governance reviewer or auditor may request raw evidence access only with explicit permission, actor ref, purpose, related Bunch ref, and audit record.

### Audit Export Policy

Audit export should be safe by default.

- Default exports include metadata, refs, gate actions, lifecycle transitions, owners, timestamps, and retention class.
- Default exports exclude raw rows, inline payloads, hidden reasoning, raw source documents, secrets, and credentials.
- Raw evidence export requires `raw_evidence` permission, reviewer or auditor role, related Bunch ref, and a recorded purpose.
- Every raw evidence access must create an audit record that can be reviewed independently from the exported payload.
- Audit exports should identify whether the Bunch completed, returned partial, blocked, waited for human input, failed, or was cancelled.
- Audit exports should be reproducible from durable records rather than from transient process logs.

### Retention Profiles

Retention should be named in records before deletion schedules are enforced. The design should support profiles such as:

| Profile | Use | Design Rule |
|---|---|---|
| `local_development` | Local MVP and tests. | May keep generated runs until manually cleaned. |
| `tenant_default` | Standard tenant operation. | Retention duration is tenant policy, not runtime code. |
| `regulated_enterprise` | Higher-control tenant operation. | Security audit should outlive debug traces; raw evidence export requires explicit approval and purpose. |

The exact retention duration, deletion schedule, and legal hold behavior are tenant and product decisions. The runtime should record enough metadata to support them without hard-coding one enterprise's policy.

### Deployment Profile Boundaries

Power Banana should distinguish deployment maturity from runtime capability:

| Deployment Profile | Allowed Scope | Not Yet Implied |
|---|---|---|
| `local_reference` | Deterministic local fixture and contract tests. | Production tenancy, external tools, multi-user operation. |
| `developer_sandbox` | Candidate scenarios, evaluator development, replay fixtures. | Production Planner selection. |
| `pilot_tenant` | Narrow enabled scenario under named owners and review gates. | Broad enterprise rollout. |
| `production_tenant` | Enabled scenarios with owners, audit, retention, rollback, and operator procedures. | Unlimited autonomy or unmanaged tools. |

The approved deployment path is:

```text
local_reference -> developer_sandbox -> pilot_tenant
```

The current repository is `local_reference`. The next environment target is `developer_sandbox`, followed by a narrow `pilot_tenant` for the first governed data-processing scenario. `production_tenant` design remains a later hardening target after pilot evidence proves failure closure, promotion governance, raw evidence controls, and operator procedures.

### Developer Sandbox Entry Criteria

The project may move from `local_reference` to `developer_sandbox` for the data-processing scenario when:

- The successful reference run still passes full regression.
- Unsupported data-processing questions produce `needs_clarification` rather than false success.
- Missing file, empty file, missing column, and non-numeric value paths close through governed records.
- Scenario Promotion Record and approval task shapes are defined.
- Actor registry fixtures exist for `business_owner`, `technical_owner`, `governance_reviewer`, `auditor`, and `runtime_operator`.
- Raw evidence export is disabled by default in audit summaries.

The implementation-level contract for this transition is `docs/numbered-reference/12-developer-sandbox-implementation-contract.md`. It fixes the current Developer Sandbox scope as a single `tenant_sandbox`, fixed actor fixtures, mock/local external integrations, structured `PolicyDecision` records, record-only approval and notification tasks, partially enforced operator controls, redacted raw evidence access, local metrics summaries, current-reference failure sequences, and readiness tests.

The ordered implementation path for that contract is `docs/numbered-reference/13-developer-sandbox-implementation-plan.md`.

### Pilot Tenant Entry Criteria

The project may move from `developer_sandbox` to `pilot_tenant` when:

- A candidate data-processing Scenario Pack has business and technical owners.
- The Scenario Pack has input contract, Evaluation Contract, tool policy, Human Gate policy, artifact schemas, golden tests, and failure-path tests.
- Replay fixtures cover `completed` and at least two non-success paths.
- Promotion approval by `business_owner` and `technical_owner` is recorded.
- Pilot users, allowed file types, maximum file count, and data sensitivity assumptions are documented.
- Operators can pause, inspect, disable, and replay pilot Bunches.

### Pilot Exit Criteria

The pilot may be considered successful when:

- Supported tasks complete with evidence-backed reports.
- Unsupported or ambiguous tasks produce useful clarification gates.
- Raw evidence access is rare, purposeful, and fully audited.
- No pilot scenario requires unmanaged network tools, external write-back, or source overwrite.
- Business owner, technical owner, and runtime operator agree the scenario's limitations are understandable.
- Known failures have replayable records and clear user-facing outcomes.

## Platform Operations And SLO Model

Enterprise operation should make runtime health visible without requiring operators to inspect raw business evidence. Operational controls act on Bunch refs, scenario refs, connector refs, and policy refs.

Operational status lanes:

| Lane | Meaning | Typical Owner |
|---|---|---|
| `intake` | Request accepted or rejected before Bunch execution. | Control Plane |
| `planning` | Scenario binding, Context Bundle creation, Planner output, and plan validation. | Execution Plane plus Governance Plane |
| `running` | Tool, Skill, Sub-Agent, evaluator, and artifact work is active. | Execution Plane |
| `waiting_for_human` | The Bunch is paused on a Human Gate or approval task. | Governance Plane |
| `paused` | An authorized operator or policy has paused execution. | Operations Plane |
| `terminal` | The Bunch is completed, partial, blocked, failed, cancelled, or quarantined. | Evidence Plane plus Operations Plane |
| `dead_letter` | The Bunch or event cannot be safely processed without operator review. | Operations Plane |

Required operator controls before broad enterprise use:

- Pause or resume a Bunch by ref.
- Disable a Scenario Pack version in a scope.
- Disable a tool or connector policy in a scope.
- Quarantine a Bunch, scenario version, connector, or tenant-scoped resource.
- Freeze scenario promotion while evidence is under review.
- Export redacted audit summaries.
- Start replay validation for one Bunch or a bounded set of Bunches.
- Record an incident note linked to refs, not raw payloads.

Recommended platform metrics:

| Metric | Why It Matters |
|---|---|
| Bunch creation, completion, partial, blocked, failed, cancelled, and quarantined counts | Shows runtime outcome distribution. |
| Bunch latency by scenario, tenant, and deployment profile | Shows user-facing reliability and bottlenecks. |
| Human Gate wait time and decision distribution | Shows where autonomy stops and where user clarification is common. |
| ToolGateway success, error, timeout, retry, and policy-denial rates | Shows connector health and policy friction. |
| Evaluation block, warning, and clarification rates | Shows scenario quality and evaluator strictness. |
| Replay mismatch rate | Shows whether durable records are sufficient and stable. |
| Raw evidence access count by actor, purpose, and scenario | Shows sensitive access pressure. |
| Audit export count and redaction result | Shows compliance and evidence-handling activity. |
| Resource lock wait time and lease expiry count | Shows future Trunk scheduling pressure. |

SLO maturity should follow deployment maturity:

| Deployment Profile | SLO Position |
|---|---|
| `local_reference` | No availability SLO. Deterministic tests and CLI verification are the reliability target. |
| `developer_sandbox` | Diagnostic reliability only. Failures must be reproducible, but user-facing uptime is not promised. |
| `pilot_tenant` | Narrow operational goals should be documented for the pilot scope: supported hours, response target, recovery target, owner contacts, and escalation path. |
| `production_tenant` | Formal SLOs require hardened multi-tenant operations, security review, operator runbooks, backup/restore, incident response, and support ownership. |

The platform should not claim production readiness until operator controls, audit exports, replay validation, failure closure, promotion approvals, raw evidence controls, and tenant boundaries are exercised in pilot evidence.

## Documentation Governance

Future design work should follow this rule:

- `docs/powerbanana-current-design.md` is the current authority.
- `docs/numbered-reference/02-scenario-agnostic-runtime-contract-design.md` is normative for concrete runtime contracts.
- docs/numbered-reference/05-reference-prototype-and-regression.md preserves the current data-analysis fixture details.
- docs/numbered-reference/06-operational-guide.md preserves local operation and repository workflow notes.
- docs/numbered-reference/07-legacy-design-source-summary.md preserves historical rationale without acting as a contract source.
- Older design documents are historical or reference material.
- New topic specs may be created for focused design work, but they must live under `docs/numbered-reference/`.
- Once a topic spec is accepted, its current decisions should be merged back into this document.
- Implementation plans should cite this document first.
- The accepted near-term migration route is detailed in `docs/numbered-reference/03-scenario-agnostic-runtime-migration-design.md`; this document keeps the authority-level summary.

Design document naming rules:

- Keep the authority file unnumbered as `docs/powerbanana-current-design.md`.
- Keep all non-authority Markdown design documents in `docs/numbered-reference/`.
- Use a two-digit numeric prefix plus a lowercase kebab-case slug: `NN-topic-name.md`.
- Assign numbers by design authority and reading order: accepted contract supplements first, accepted migration routes and implementation plans next, current module references next, operational repository notes next, then historical or superseded material.
- When adding a new accepted supplement, place it near the design it extends. Renumber only when the improved reading order is worth the churn.
- Drafts that are not yet accepted may use the next available number with a clear status line, such as `Status: Draft`.
- Superseded documents keep their historical title but add a `-superseded` suffix to the filename and a `Superseded by:` line near the top.
- Slugs should describe stable design scope, not temporary task wording. Prefer `scenario-agnostic-runtime-contract-design` over `new-runtime-notes`.
- Do not include dates in new filenames unless preserving an existing historical document name or separating multiple dated decision records on the same topic.
- Markdown H1 titles should omit the numeric prefix unless the number is part of the actual design name.

## Migration Phases

Power Banana should evolve in phases:

1. **Define the scenario-independent runtime kernel.** Stabilize Banana Bunch identity, lifecycle, Blackboard, ToolGateway, Evaluation Runner, Human Gate, Checkpoint Writer, registry, permission, error, and observability contracts without making the first data-processing scenario production-selectable too early.
2. **Add Scenario Pack and Evaluation Contract schema/linting.** Require every enabled Scenario Pack to have a valid paired Evaluation Contract before the Planner can select it. Include `reference` Scenario Pack status and the complete Evaluation Contract gate-action set.
3. **Convert the existing data-analysis path into a reference scenario fixture.** Preserve existing behavior as a candidate or reference Scenario Pack for regression and compatibility testing, not as the chosen first product scenario.
4. **Centralize Banana Bunch identity and refs.** Introduce a Banana Bunch-aware identity and ref builder before replacing legacy `task_001` and `data_file_analysis` references.
5. **Add minimal checkpoint ownership.** Introduce Banana Bunch Checkpoint Writer as the only writer for lifecycle continuity state; checkpoints store refs and phase metadata, not business evidence.
6. **Make evaluation contract-driven.** Pin each Banana Bunch to a Scenario Pack and Evaluation Contract version, then run stage checks from that contract while preserving required baseline evaluators.
7. **Persist and replay Blackboard state.** Move toward append-only durable events, structured entries, artifact versions, evaluations, gates, vocabulary suggestions, and replay snapshots.
8. **Promote the first production data-processing scenario.** Enable one data-processing Scenario Pack only after the runtime kernel, scenario schema, evaluation contract, identity/ref layer, checkpoint model, replay model, owners, pilot scope, and failure-closure evidence are stable.
9. **Add Banana Trunk scheduling.** Add queues, priorities, resource locks, user-message routing, checkpoint-only pause/resume, and cross-Bunch access records only after single-Bunch execution is governed, checkpointed, replayable, and scenario-independent.

## Non-Goals For The Initial Runtime Pass

The initial runtime pass should not include:

- General natural-language analytics.
- LLM planning.
- Multi-table joins.
- Database connections.
- External write-back.
- Parallel DAG execution.
- Mid-tool-call preemption.
- Speculative parallel execution across Bunches without explicit resource-lock policy.
- Banana Trunk scheduling before single-Bunch Scenario Pack, Evaluation Contract, identity, checkpoint, and replay gates are stable.
- Long-term industry knowledge storage.
- Automatic memory-driven behavior changes.
- Automatic activation of LLM-suggested rules.
- Enabling the first production data-processing Scenario Pack before the scenario-independent runtime kernel, schema contracts, owners, pilot scope, and failure-closure evidence are stable.
- Treating the current sales-channel data-analysis prototype as the production data-processing Scenario Pack.
- Cross-bunch evidence merging without explicit policy.
- Cross-bunch writes from one Bunch into another Bunch Blackboard.
- Direct Bunch-to-Bunch event delivery.
- Event payloads that embed raw business evidence.
- Industry-specific business rules hard-coded into the core runtime.
- Sub-Agent outputs that bypass Bunch Blackboard artifact records.
- Enabled scenarios without a valid paired Evaluation Contract.
- Scenario activation that bypasses enabled lint rules.
- Runtime implementation that invents new core record shapes outside the accepted runtime contract supplement.

## Success Criteria

### Product-Level Success Criteria

Power Banana succeeds at the product level when:

- A business user can understand the status and final answer of a governed task without trusting hidden agent reasoning.
- A governance reviewer can see why the runtime paused, escalated, blocked, returned partial, or allowed continuation.
- An auditor can reconstruct the material decision chain from durable refs, events, artifacts, evaluations, gates, checkpoints, and replay records.
- A developer can add a new governed business scenario by extending Scenario Packs, Evaluation Contracts, tools, Skills, artifact schemas, vocabularies, and tests rather than changing the runtime kernel.
- Unsupported tasks produce explicit governed outcomes rather than plausible but unsupported answers.
- The reference fixture remains a runtime proof, not an accidental product commitment.
- Runtime confidence comes from evidence, contracts, evaluation, and human decisions rather than model fluency.

### Runtime And Architecture Success Criteria

The current design is successful when:

- There is one clear implementation authority.
- The runtime kernel is scenario-independent and auditable.
- Scenario policy, evaluation policy, runtime execution, and memory/checkpoint responsibilities are distinct.
- Enabled Scenario Packs are backed by valid Evaluation Contracts and pass schema lint before the Planner can select them.
- Runtime records, refs, registries, permissions, errors, and observability fields are stable enough to drive implementation planning.
- The current sales-channel data-analysis prototype can run as a reference fixture without defining the full data-processing product scope.
- Runtime ids and refs are created through a Banana Bunch-aware identity/ref layer rather than scattered hard-coded task refs.
- Evaluation results cite the pinned Scenario Pack and Evaluation Contract versions.
- Every final answer is backed by Banana Bunch Blackboard artifacts and Evaluation results.
- Banana Bunch checkpoints are writer-owned continuity records and do not contain raw business evidence.
- Human approval is required for ambiguous or policy-changing paths.
- Durable Blackboard events and entries can replay completed, partial, blocked, and clarification paths.
- Future scenarios can be added by extending Scenario Packs, Skills, evaluators, and tests without rewriting the runtime kernel.
- Agent-intelligence maturity claims are backed by Planner scorecards, plan validation, Sub-Agent envelopes, Memory lifecycle records, Evaluator Strategy calibration, and readiness evidence packages as defined in `docs/numbered-reference/14-agent-runtime-intelligence-design.md`.
- Higher-maturity agent claims also require Autonomy Policy, Evaluator Registry version governance, Sub-Agent runner attempt semantics, memory retention and revocation, schema/lint enforcement, documentation consistency checks, context assembly and redaction records, decision explanation records, tool capability and risk records, feedback and improvement records, quality claim and uncertainty records, requirements trace and design clarification records, runtime interface boundaries, policy decision records, lifecycle transition records, concurrency and idempotency records, migration compatibility rules, resource budget enforcement, stable error taxonomy, evidence lineage graphs, extension manifests, audit export packages, implementation handoff packages, release and rollback control, verification matrix evidence, human operating surface records, model and prompt governance, data privacy controls, tenant isolation tests, pilot evidence packages, production readiness evidence, operator runbooks, dead letter handling, incident records, threat-model controls, and payload-safe observability.
- Multiple business tasks can be represented as separate `banana_bunch_<id>` instances connected by Banana Trunk without mixing their private Banana Bunch Blackboards.
- Every Banana Bunch has an explicit lifecycle state, every state transition creates an auditable checkpoint record, and terminal states are read-only for new business artifacts.
- Inside a Bunch, Main Agent delegation, Sub-Agent execution, artifact writing, evaluation, Human Gates, retries, and final reporting follow the internal execution protocol.
- Trunk can monitor and summarize Bunches through explicit read levels without default access to raw Bunch evidence.
- Trunk can admit, queue, pause, resume, or cancel Bunches through lifecycle state, priority, resource locks, and auditable schedule-decision records.
- Trunk and Bunches communicate through explicit, idempotent, auditable events that carry refs instead of raw business evidence.
- Cross-industry behavior is added through Scenario Packs, Evaluation Contracts, Domain Vocabulary, Tool Policy, Human Gate Policy, Artifact Schemas, and tests rather than core runtime rewrites.
- Cross-bunch comparisons create auditable access records and require evaluation when they make new business claims.
