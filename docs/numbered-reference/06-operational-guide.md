# Operational Guide

Status: Operational Reference
Current authority: `docs/powerbanana-current-design.md`
Date: 2026-06-19

## Purpose

This document consolidates local running, verification, repository hygiene, and GitHub Pages workflow notes.

## Local Python

Interactive CLI:

```powershell
cd C:\MyProject\AgentX
python -m powerbanana.cli --interactive
```

Single-run JSON mode:

```powershell
cd C:\MyProject\AgentX
python -m powerbanana.cli evals\golden_cases\conversion_rate_basic.csv "Which channel has the highest conversion rate?"
```

## Editable Install

```powershell
cd C:\MyProject\AgentX
python -m pip install -e .
powerbanana
```

## Docker

Build:

```powershell
docker build -t powerbanana .
```

Run:

```powershell
docker run --rm -it -v ${PWD}:/data powerbanana
```

Inside the container, use mounted paths such as:

```text
/data/evals/golden_cases/conversion_rate_basic.csv
```

## Verification

Run the core test suite:

```powershell
python -m unittest discover -s tests
```

Run golden and calibration suites:

```powershell
python -c "from pathlib import Path; from powerbanana.evals import GoldenCaseRunner; print(GoldenCaseRunner(Path('evals/golden_cases')).run_all())"
python -c "from pathlib import Path; from powerbanana.evals import CalibrationRunner; print(CalibrationRunner(Path('evals/calibration_cases')).run_all())"
```

For planner and vocabulary reference checks, see `05-reference-prototype-and-regression.md`.

## Repository Hygiene

Commit files that define expected behavior. Keep private or generated files local.

| Path | Keep In Git | Reason |
|---|---|---|
| `powerbanana/` | Yes | Runtime source code. |
| `config/planner_lexicon.csv` | Yes | Governed planner vocabulary. |
| `config/analysis_terms.csv` | Yes | Governed analysis vocabulary. |
| `tests/` | Yes | Automated regression tests. |
| `evals/planner_cases/` | Yes | Synthetic planner scenario cases. |
| `evals/vocabulary_cases/` | Yes | Synthetic vocabulary advisor cases. |
| `evals/golden_cases/` | Yes | Synthetic end-to-end golden cases. |
| `evals/calibration_cases/` | Yes | Evaluator calibration cases. |
| `evals/fixtures/` | Yes | Shared synthetic fixtures. |
| `docs/` | Yes when publishing docs from the repo | Documentation source. |

Keep these local or ignored:

| Pattern | Reason |
|---|---|
| `runs/` | Local snapshots, replay output, review logs, and generated drafts. |
| `local_data/`, `private_data/`, `user_uploads/` | Real or private datasets. |
| `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/` | Tool caches. |
| `.coverage`, `coverage.xml`, `htmlcov/` | Coverage reports. |
| `*.log` | Local runtime logs. |

## Change Workflow

For each future change:

1. Update source code and tests.
2. Update documentation when behavior or contracts change.
3. Run unit tests, golden cases, and calibration cases that cover the change.
4. Commit the change.
5. Push to GitHub when ready.

Suggested pre-push check:

```powershell
git status --short
python -m unittest discover -s tests
```

## GitHub Pages

The documentation is prepared for GitHub Pages from the `docs/` directory.

In GitHub:

1. Open repository settings.
2. Go to Pages.
3. Set source to `Deploy from a branch`.
4. Select branch `main`.
5. Select folder `/docs`.

After the next push, GitHub Pages will publish the documentation site.

## Former Topics Absorbed Here

The following former topic groups were consolidated into this document. Retired filenames are intentionally omitted to keep routine searches focused on current docs.

| Former Topic Group | Retained Content |
|---|---|
| Local deployment notes | Local Python, editable install, Docker, verification. |
| Repository hygiene notes | Git/ignore hygiene and generated/private file boundaries. |
| Repository workflow notes | Change workflow and GitHub Pages notes. |