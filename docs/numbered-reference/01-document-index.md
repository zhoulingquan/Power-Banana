# Power Banana Design Documentation

Power Banana keeps one current authority plus a small set of implementation-facing references.

## Current Authority

Use [Power Banana Current Design](../powerbanana-current-design.md) as the source of truth for product direction, architecture boundaries, and implementation sequencing.

For concrete runtime record shapes, refs, schema fields, gate actions, permissions, recovery, audit, ToolGateway policy, Human Gate decisions, and scenario promotion contracts, use [02 Power Banana Scenario-Agnostic Runtime Contract Design](02-scenario-agnostic-runtime-contract-design.md) as the normative source unless the current design explicitly overrides it.

## Active Documents

| Order | Page | Purpose |
|---|---|---|
| 00 | [Power Banana Current Design](../powerbanana-current-design.md) | Current product, architecture, boundary, and sequencing authority. |
| 01 | [Document Index](01-document-index.md) | Reading order and scope map. |
| 02 | [Scenario-Agnostic Runtime Contract Design](02-scenario-agnostic-runtime-contract-design.md) | Normative runtime contracts: refs, records, lifecycle, schema, gates, permissions, recovery, audit, ToolGateway, Human Gate, scenario promotion. |
| 03 | [Scenario-Agnostic Runtime Migration Design](03-scenario-agnostic-runtime-migration-design.md) | Migration route from current prototype to scenario-agnostic runtime. |
| 04 | [Scenario-Agnostic Runtime Implementation Roadmap](04-scenario-agnostic-runtime-implementation-plan.md) | Current MVP baseline roadmap, migration mapping, and implementation package index. |
| 05 | [Reference Prototype And Regression Design](05-reference-prototype-and-regression.md) | Consolidated v0.1 data-analysis fixture, planner, lexicon, Blackboard, evaluation, vocabulary, golden, and calibration notes. |
| 06 | [Operational Guide](06-operational-guide.md) | Local run, verification, repository hygiene, change workflow, and GitHub Pages notes. |
| 07 | [Legacy Design Source Summary](07-legacy-design-source-summary.md) | Historical source summary for older large or superseded designs that have been merged out of the active set. |
| 08 | [Phase A Kernel Contract Base Plan](08-phase-a-kernel-contract-base-plan.md) | Baseline-implemented Phase A contract intent and from-scratch reconstruction reference. |
| 09 | [Phase B Governed Execution Shell Plan](09-phase-b-governed-execution-shell-plan.md) | Baseline-implemented Phase B shell intent and from-scratch reconstruction reference. |
| 10 | [Phase C Single-Bunch MVP Plan](10-phase-c-single-bunch-mvp-plan.md) | Baseline-implemented Phase C MVP intent and from-scratch reconstruction reference. |
| 11 | [Agent-Ready Project Build Plan](11-agent-ready-project-build-plan.md) | Current agent handoff for preserving, hardening, or explicitly rebuilding the local runnable MVP. |
| 12 | [Developer Sandbox Implementation Contract](12-developer-sandbox-implementation-contract.md) | Implementation-level contract for moving from `local_reference` to `developer_sandbox`: configs, fixtures, records, APIs, failure sequences, and readiness tests. |
| 13 | [Developer Sandbox Implementation Plan](13-developer-sandbox-implementation-plan.md) | Ordered implementation plan for the Developer Sandbox contract: phases, files, tests, guardrails, and final acceptance commands. |
| 14 | [Agent Runtime Intelligence Design](14-agent-runtime-intelligence-design.md) | Agent-intelligence contracts and maturity standards: Planner scoring, plan validation, Autonomy Policy, Sub-Agent runner/conflicts, Memory lifecycle, Evaluator Registry/calibration, schema/lint governance, documentation consistency, model/prompt governance, context assembly, decision explanation, tool risk, feedback learning, quality claims, uncertainty, requirements traceability, data privacy, tenant isolation, governed data processing, lifecycle state machines, migration compatibility, resource budgets, release/change control, runtime interfaces, policy decisions, concurrency/idempotency, error taxonomy, evidence lineage, extension authoring, audit export, implementation handoff packages, verification matrix, human operating surfaces, production readiness, pilot evidence, operator runbooks, dead letters, incidents, threat model, and observability. |

## Consolidated Design Scope

The active design defines a scenario-agnostic enterprise agent runtime:

- Banana Tree, Banana Trunk, and Banana Bunch runtime boundaries.
- Target users, operating roles, governance-first principles, failure philosophy, and failure closure matrix.
- Enterprise platform architecture separates Control Plane, Execution Plane, Evidence Plane, Governance Plane, Integration Plane, and Operations Plane ownership.
- Reliability architecture covers append-only records, idempotency, lifecycle state machines, checkpoints, locks/leases, bounded retry, quarantine, circuit breakers, outbox/inbox records, and replay validation.
- Enterprise security and trust architecture covers zero-trust context, policy enforcement points, secret handling, tenant isolation, and cross-Bunch evidence boundaries.
- Platform operations and SLO model covers operational status lanes, operator controls, metrics, deployment-profile SLO maturity, and production-readiness evidence.
- Scenario-agnostic runtime records, refs, permissions, errors, registries, and observability contracts.
- Scenario Pack and Evaluation Contract schemas for bounded business workflows.
- First production-level scenario direction: governed data processing, while the current sales-channel fixture remains reference-only.
- Initial data-processing scenario guardrails: validation, cleaning plans, summarization, transformation preview, metric computation, evidence-backed reports, CSV-first and one-file pilot assumptions.
- Scenario Pack strategic positioning as governed business capability declarations rather than prompt bundles, scripts, or plugin-marketplace entries.
- Scenario promotion flow, promotion checklist, owner requirements, rollback expectations, and durable promotion records.
- Promotion approval actor model and approval task lifecycle for business and technical owner confirmation.
- Confirmed promotion approval model: pilot approval by `business_owner` and `technical_owner`, with `governance_reviewer` added for production promotion.
- Deterministic candidate planning before DAG execution.
- Strict plan validation before DAG execution.
- Governed planner lexicon and scenario classification for the reference fixture.
- Runtime-owned Blackboard events, artifact versions, evaluations, gates, and checkpoints.
- ToolGateway mediation, context security, Human Gates, and report evidence support.
- Golden cases, calibration cases, replay snapshots, and contract linting.
- Append-only Blackboard/Event Store, artifact schemas, trust-labeled Context Bundles, ToolGateway policy, Evaluation aggregation, Human Gate protocol, error recovery, audit retention, component registry versioning, scenario promotion gates, and the Single-Bunch MVP slice.
- Current baseline includes Phase A Event Store, Artifact Schema, and Evaluation Aggregation behavior.
- Current baseline includes Phase B Context Bundle, read/compute-only ToolGateway policy, Human Gate records, recovery, audit, checkpoints, and replay behavior.
- Current baseline includes Phase C Single-Bunch MVP integration and promotion-readiness guards.
- Capability maturity levels distinguish local reference fixture, governed Single-Bunch execution, governed failure closure, scenario extension readiness, Trunk coordination, and enterprise operating readiness.
- Enterprise operating governance covers role boundaries, access levels, audit export policy, retention profile names, and deployment profile boundaries.
- Confirmed deployment path: `local_reference -> developer_sandbox -> pilot_tenant`; production tenancy is deferred.
- Developer sandbox, pilot tenant entry criteria, and pilot exit criteria for the first governed data-processing scenario.
- Developer Sandbox implementation contract defines mock/local fixtures, single sandbox tenant, fixed actors, structured policy decisions, operator actions, raw evidence access, metrics summaries, failure record sequences, and readiness tests.
- Developer Sandbox implementation plan defines the ordered build path from baseline verification through config, actors, policy, operator controls, raw evidence, metrics, readiness CLI, and failure sequence tests.
- Agent Runtime Intelligence design defines Planner Candidate, Planner Trace, Planner Scorecard, Plan Validation Result, Frozen Plan, Plan Revision, Autonomy Policy, Sub-Agent Task/Result/Attempt/Conflict records, Memory Candidate/Adoption/Active/Review/Revocation records, Evaluator Strategy/Selection/Registry/Calibration/Rollback records, an agent capability maturity model, schema/lint governance, documentation consistency checks, model invocation and prompt governance, context assembly and redaction records, decision explanation records, tool capability and risk records, feedback and improvement records, quality claim and uncertainty records, requirements trace and design clarification records, governed data-processing Scenario Pack boundaries, data privacy and tenant isolation rules, lifecycle transition records, contract migration records, runtime budget and usage records, runtime change records, runtime interface manifests, policy decision records, lock lease and idempotency records, error envelopes, evidence lineage records, extension manifests, audit export packages, implementation handoff packages, verification matrix records, human action records, production readiness records, pilot evidence packages, operator runbooks, dead letter records, incident records, agent threat model, observability metrics, and readiness evidence packages.
- Confirmed raw evidence policy: no default export; reviewer or auditor access requires permission, purpose, actor ref, related Bunch ref, and audit record.
- Product-level success criteria require explainable task status, auditable decision chains, explicit unsupported-task outcomes, and runtime confidence based on evidence and contracts.
- Recommended next work is the Agent Runtime Intelligence contract-slice implementation plan at `docs/superpowers/plans/2026-07-01-powerbanana-agent-runtime-intelligence-contract-slice.md`, while `11-agent-ready-project-build-plan.md` remains the broader continuation-hardening handoff.

## Reference Fixture Scope

The current sales-channel data-analysis path remains a reference prototype and regression fixture for:

- CSV files.
- Simple XLSX files when `openpyxl` is installed.
- Single-table metric ranking for conversion rate, revenue, orders, and visits.
- Optional real LLM vocabulary advisor for candidate-only missing-term suggestions.
- Local vocabulary suggestion approval flow with dry-run, validation, golden case drafts, Planner promotion, and end-to-end golden promotion.
- Vocabulary advisor golden cases for testing LLM-style suggestion safety without real API calls.

## Out Of Scope For Initial Runtime Implementation

- Enabling the first production data-processing Scenario Pack before promotion evidence, owners, failure closure, and pilot scope are defined.
- Treating the sales-channel data-analysis prototype as the mandatory production scenario.
- General natural-language analytics.
- Multi-table joins.
- Database connections.
- Write-back, exports, or external actions.
- LLM planning.
- Banana Trunk scheduling before the Single-Bunch runtime is stable.

## Consolidated And Removed Documents

Older documents were merged into active summaries and removed from the active documentation set. To keep daily search results clean, this index names the consolidated topic groups rather than the retired filenames.

| Former Topic Group | New Home |
|---|---|
| Planner, planner lexicon, Task Blackboard, Evaluation Layer, regression, calibration, analysis request, vocabulary approval, and golden promotion notes | `05-reference-prototype-and-regression.md` |
| Local deployment, repository hygiene, repository workflow, and GitHub Pages notes | `06-operational-guide.md` |
| Skill-governed runtime, memory system, superseded near-term direction, historical enterprise-agent architecture, and runtime-governance completion rationale | `07-legacy-design-source-summary.md` plus active contracts in `02` and phase/build plans in `04`, `08`, `09`, `10`, and `11` |
