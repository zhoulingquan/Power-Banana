# Legacy Design Source Summary

Status: Historical Summary
Current authority: `docs/powerbanana-current-design.md`
Date: 2026-06-19

## Purpose

This document keeps the useful lineage from older large or superseded design documents after the active design set was consolidated.

It is not a parallel source of truth. Use:

1. `docs/powerbanana-current-design.md` for product direction, architecture boundaries, and implementation sequencing.
2. `02-scenario-agnostic-runtime-contract-design.md` for concrete runtime contracts.
3. `03-scenario-agnostic-runtime-migration-design.md` for migration route.
4. `04-scenario-agnostic-runtime-implementation-plan.md` for executable implementation tasks.
5. `05-reference-prototype-and-regression.md` for the v0.1 data-analysis reference fixture.
6. `06-operational-guide.md` for local operation and repository workflow.

## Consolidated Sources

Older large or superseded design sources were consolidated by topic. Retired filenames are intentionally omitted from this active summary to keep routine searches focused on current docs.

| Former Topic Group | Disposition | Retained Ideas |
|---|---|---|
| Skill-governed runtime reference | Consolidated and removed from active docs. | Runtime governance, Scenario Packs, Skill/Tool/Evaluator registry, Sub-Agent contracts, permissions, locks, evaluation binding, observability, scenario lifecycle. |
| Runtime memory system reference | Consolidated and removed from active docs. | Memory is continuity support, not business authority; checkpoints store refs and state; Context Bundles need trust labels; process memory must not override current evidence. |
| Superseded near-term direction | Superseded and removed. | The data-analysis-first production assumption is rejected; data analysis remains only a reference fixture. |
| Historical enterprise-agent architecture | Historical source consolidated and removed from active docs. | Multi-scenario governed agent architecture, Blackboard-first collaboration, ToolGateway, Human Gate, Evaluation Layer, autonomous planning boundaries, phased platform direction. |
| Runtime-governance completion supplement | Consolidated into `02`, `04`, current design, and phase plans. | Event Store, Artifact Schema, Context Bundle, ToolGateway policy, Evaluation Aggregation, Human Gate protocol, recovery, audit, retention profiles, scenario promotion rubric, Single-Bunch MVP phases. |
## Retained Architecture Decisions

The active design keeps these decisions from the legacy sources:

- Runtime Kernel owns governance; Scenario Packs own business configuration.
- Banana Bunch owns current-run evidence; Banana Trunk coordinates across Bunches only after single-Bunch contracts are stable.
- The current data-analysis workflow is a reference fixture, not the first production product scenario.
- ToolGateway is the only path for file, shell, network, connector, or shared-state tool access.
- Human Gates produce decision refs; they do not mutate artifacts directly.
- Evaluation Contract baselines cannot be disabled by scenario-specific preferences.
- Context Bundles must separate policy, user instructions, untrusted data, tool-verified evidence, candidate LLM output, memory hints, and evaluation decisions.
- Memory and checkpoints support continuity, but current Blackboard evidence and Evaluation results decide the active run.
- Final reports must cite evaluated artifacts, warnings, or limitations.
- Production scenario promotion requires business ownership, evaluability, evidence availability, tool safety, human accountability, replayability, and measurable business value.

## Superseded Or Deferred Ideas

The active design rejects or defers these older directions:

- Selecting data analysis as the first enabled production Scenario Pack by default.
- Building Banana Trunk scheduling before single-Bunch lifecycle, checkpoints, replay, and evaluation are stable.
- Enabling parallel DAG execution in the first implementation pass.
- Allowing memory to create or override business conclusions.
- Allowing LLM-generated vocabulary, skills, scenarios, or evaluation rules to activate without review.
- Enabling external write-back or network tools before explicit policy and Human Gate coverage exists.

## Reading Rule

When this historical summary appears to conflict with an active document, the active document wins. Update this summary only when you need to explain why an older source was absorbed, rejected, or deferred.