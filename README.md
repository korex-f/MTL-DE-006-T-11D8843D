# MTL-DE-006 - UK Road Safety Data Platform

A reproducible, local data platform for ingesting, validating, transforming, and modelling official UK Department for Transport (DfT) road safety data (**Collisions**, **Vehicles**, and **Casualties**).

> **Status** Early setup - architecture and tooling decisions in progress.

## Data Source
Official GOV.UK open data (latest 5 years of collisions, vehicles, and casualties, plus the official data guide):
- [Department for Transport — Road safety open data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)

> **Data note:** These statistics cover personal-injury collisions on public roads reported to the police and recorded through the STATS19 system. They are not a record of every road incident.

## Planned Architecture
```text
Official DfT CSV files
        ↓
Raw ingestion (immutable raw layer)
        ↓
Validation & profiling
        ↓
Staging / standardisation
        ↓
Core relational models
        ↓
Curated analytical marts
        ↓
QA & analytical outputs
```

## Tech Stack (In Progress)

Language & Environment: Python (>=3.12), managed with uv

Code Quality & CI: ruff, pre-commit, GitHub Actions

Warehouse / Compute Engine: TBD (evaluating free, local-first options)

Transformation Layer: TBD

Version Control: Git & GitHub

## Repository Structure
```
.
├── .github/workflows/ci.yml   # Linting & formatting CI checks
├── docs/                      # Architecture, assumptions & data docs
├── src/uk_road_safety/        # Pipeline source code
├── submission/                # Final submission template
├── tests/                     # Unit & integration tests
├── .pre-commit-config.yaml    # Local git hooks
├── CONTRIBUTIONS.md           # Collaboration rules
├── pyproject.toml             # Project metadata & Ruff config
└── uv.lock                    # Locked dependencies
```

## Local Development Setup
```bash
# 1. Clone the repository
git clone <your-repo-url>
cd <your-repo-name>

# 2. Install dependencies
uv sync

# 3. Install pre-commit hooks
uv run pre-commit install

# 4. Run checks manually
uv run ruff check .
uv run ruff format --check .
```

## Roadmap

[x] Initial repository structure & uv setup

[x] CI workflow (ruff lint & format) and pre-commit hooks

[ ] Finalise storage/warehouse & transformation stack

[ ] Raw data ingestion & immutable raw layer

[ ] Schema validation & data profiling

[ ] Staging, core relational models & analytical marts

[ ] Documentation, QA & final submission (v1.0-mettelo-submission)
