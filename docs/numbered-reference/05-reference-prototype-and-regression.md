# Reference Prototype And Regression Design

Status: Consolidated Reference
Current authority: `docs/powerbanana-current-design.md`
Date: 2026-06-19

## Purpose

This document preserves the useful v0.1 prototype, planner, vocabulary, Blackboard, evaluation, and regression details after the older narrow reference specs were consolidated.

The current data-analysis path is a reference fixture. It proves runtime mechanics, but it is not the selected first production scenario.

## Reference Prototype Boundary

The reference fixture covers one deterministic data-analysis workflow:

```text
user request
-> deterministic planner
-> planner evaluation
-> plan validation and freeze
-> data profile agent
-> data analysis agent
-> report agent
-> evaluation and report publication
```

The fixture may remain available for regression and compatibility work when it stays `reference` or otherwise non-production-selectable.

It must not define platform scope for:

- First production Scenario Pack selection.
- General natural-language analytics.
- Multi-table joins or database access.
- External write-back.
- LLM planning.
- Parallel DAG execution.

## Planner Boundary

`DeterministicDataFilePlanner` is intentionally small and deterministic.

It may:

- Load `config/planner_lexicon.csv` and classify known question patterns.
- Load `config/analysis_terms.csv` and parse supported metric-analysis requests.
- Emit a candidate `TaskPlan`, `PlannerTrace`, and optional `AnalysisRequest`.
- Record planner trace entries for evaluation and final reporting.
- Route ambiguous, unsupported, or unknown scenarios to clarification before data access.

It must not:

- Execute tools.
- Read datasets directly.
- Mutate files.
- Decide final answers.
- Make unsupported scenarios executable.

Future planners, including LLM-assisted planners, must preserve the same boundary: produce candidate plans and auditable traces, then let Evaluation and Plan Validation decide whether execution can continue.

## Planner Lexicon And Vocabulary Governance

The governed planner lexicon combines scenario rules, phrase groups, negative terms, confidence scoring, and pending suggestions.

Active local files:

| File | Purpose |
|---|---|
| `config/planner_lexicon.csv` | Scenario classification terms and warnings. |
| `config/analysis_terms.csv` | Metric, rank direction, and group-by extraction vocabulary. |
| `evals/planner_cases/` | Planner classification golden cases. |
| `evals/vocabulary_cases/` | Fake-LLM vocabulary advisor safety cases. |

The safe expansion loop is:

1. Planner or evaluation identifies a missing term or misclassification.
2. A candidate suggestion is recorded with `pending_user_approval`.
3. A user previews the exact CSV row with `--dry-run`.
4. Approval writes to the local vocabulary CSV and records validation output.
5. The reviewed change is promoted into planner and, when applicable, end-to-end golden cases.
6. Regression and calibration suites must pass before the new vocabulary is treated as stable.

Useful commands:

```powershell
python -m powerbanana.cli vocab suggest --question "哪个地区收入最高？" --columns region,revenue --dry-run
python -m powerbanana.cli vocab list
python -m powerbanana.cli vocab approve vocab_000001 --dry-run
python -m powerbanana.cli vocab approve vocab_000001
python -m powerbanana.cli vocab promote-golden vocab_000001 --question "哪个地区收入最高？" --matched-signal "收入" --expected-metric revenue
python -m powerbanana.cli vocab promote-e2e-golden vocab_000001 --dataset samples\region_revenue.csv --question "哪个地区收入最高？" --expected-metric revenue
python -m powerbanana.cli vocab reject vocab_000001 --note "Rejected after review"
```

LLM vocabulary suggestions are candidate sources only. They must be validated locally, require user approval, and must not mutate CSV vocabulary automatically.

## Task Blackboard Compatibility

The current prototype uses `TaskBlackboard` as a single-task collaboration surface. It writes structured entries that map forward to the Banana Bunch Blackboard/Event Store contract.

Current entry fields:

| Field | Purpose |
|---|---|
| `entry_id` | Stable entry id. |
| `entry_type` | Category such as `planner_trace`, `artifact`, `security_finding`, `evaluation`, or `vocabulary_suggestion`. |
| `owner_agent_id` | Agent or layer that owns the entry. |
| `source_ref` | Source of the entry. |
| `target_ref` | Blackboard URI for the written fact. |
| `visibility_scope` | Intended visibility boundary. |
| `confidence` | Confidence attached to the entry. |
| `version` | Entry or artifact version. |
| `payload` | Structured payload. |
| `audit_ref` | Event id that records the write. |

Events answer what happened and when. Entries answer what structured fact exists. The future Event Store must preserve that distinction.

## Evaluation Compatibility

The prototype evaluation layer is deterministic and extensible. Its useful concepts have been absorbed into the runtime contract, especially stage checks, baseline evaluators, gate actions, and aggregation.

Current evaluated targets include:

| Target | Meaning |
|---|---|
| Planner trace | Checks intent consistency and confidence before plan freeze. |
| Planner routing gate | Blocks or clarifies unsupported, ambiguous, or unknown requests before data access. |
| Vocabulary suggestion gate | Keeps vocabulary expansion behind validation and human approval. |
| Analysis result | Recomputes and checks derived metric outputs. |
| Task stop condition | Checks whether the task is actually complete. |

Current gate actions map forward to the runtime contract:

```text
pass
pass_with_warning
return_partial
needs_clarification
human_review
block
```

`needs_more_evidence` is part of the scenario-agnostic contract even if the current prototype mostly uses clarification, partial, review, or block paths.

## Regression And Calibration Assets

Power Banana uses four regression asset families:

| Suite | Path | Purpose |
|---|---|---|
| Planner golden cases | `evals/planner_cases/` | Protect deterministic scenario classification. |
| Vocabulary advisor golden cases | `evals/vocabulary_cases/` | Test LLM-style suggestion boundaries without real LLM calls. |
| End-to-end golden cases | `evals/golden_cases/` | Test product behavior, traces, answer status, security findings, and evaluation result. |
| Calibration cases | `evals/calibration_cases/` | Test evaluator judgment directly against structured fixtures. |

Run all relevant checks:

```powershell
python -m unittest discover -s tests
python -c "from pathlib import Path; from powerbanana.evals import PlannerGoldenCaseRunner; print(PlannerGoldenCaseRunner(Path('evals/planner_cases')).run_all())"
python -c "from pathlib import Path; from powerbanana.evals import VocabularyAdvisorGoldenCaseRunner; print(VocabularyAdvisorGoldenCaseRunner(Path('evals/vocabulary_cases')).run_all())"
python -c "from pathlib import Path; from powerbanana.evals import GoldenCaseRunner; print(GoldenCaseRunner(Path('evals/golden_cases')).run_all())"
python -c "from pathlib import Path; from powerbanana.evals import CalibrationRunner; print(CalibrationRunner(Path('evals/calibration_cases')).run_all())"
```

## Narrow Specs Absorbed Here

The following former topic groups were consolidated into this document. Retired filenames are intentionally omitted from this active reference to keep routine searches focused on current docs.

| Former Topic Group | Retained Content |
|---|---|
| Planner and planner lexicon notes | Planner boundary, deterministic flow, plan validation, lexicon, vocabulary suggestion, approval, and golden promotion flow. |
| Task Blackboard notes | Entry schema and event/entry distinction. |
| Evaluation Layer notes | Evaluators, gate actions, user-friendly evaluation setup, and goal judge direction. |
| Regression and calibration notes | Regression suite families and runner commands. |
| Analysis request and vocabulary workflow notes | `AnalysisRequest` compatibility, optional LLM vocabulary suggestion boundary, approval/rejection review flow, and local validation before CSV mutation. |
| Golden promotion notes | Planner golden promotion and end-to-end golden promotion. |