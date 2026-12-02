# Enterprise Spare Parts AI — Demand Forecasting & Inventory Policy

An end-to-end planning system for a motorcycle spare-parts distributor that imports on a **4-month lead time** and orders **monthly**. It forecasts demand per part, classifies tens of thousands of SKUs, and sets **safety stock, reorder level and reorder quantity** for each one, then produces a buyer-ready monthly order. Results are served through a **FastAPI** service and a React dashboard.

> **Data notice:** this repository contains code only. Source workbooks, derived tables and reports live under `data/`, which is git-ignored, and no business records or figures are committed. Tests use synthetic data.

## What it does

| Area | Highlights |
|---|---|
| **Data foundation** | Typed ingestion of SAP ERP exports to Parquet; pandera contracts at every stage boundary; rejected rows go to an exceptions table with a reason, never dropped silently |
| **Part identity** | Resolves supersession chains so each physical part has one active SKU, so demand isn't split across old and new part numbers |
| **Catalogue extraction** | Parses Yamaha PDF parts catalogues (pdfplumber / PyMuPDF) into model, colour-variant and section-level part lists, stored in PostgreSQL |
| **Classification** | ABC (value), XYZ (variability) and FSN (movement) classes plus a rule-based part-behaviour class |
| **Forecasting** | Rolling-origin backtests choose a model per segment (statsforecast, LightGBM/XGBoost, moving-average baselines, scored on RMSSE), with the final 12 months sealed as a holdout. Motorcycle units in operation (UIO) by age cohort drive the vehicle-parc signal |
| **Inventory policy** | (R,S), (R,s,S), on-demand and no-stock policies over a 5-month protection interval; reorder decisions use inventory position (on hand + on order − backorders), not on-hand alone |
| **Acceptance gate** | Policies are simulated on the holdout and must beat the baseline on fill rate **and** inventory value; a win on one axis is reported as a trade-off, not a pass |
| **Monthly order** | Buyer-ready order with EOQ / MOQ / pack-size rounding, a stop-and-ask review queue for unusual lines, and Excel export |
| **Serving** | FastAPI endpoints over published marts, plus a React + Vite dashboard (sales, forecasts, classification, inventory status, order plan, catalogues) |

## Architecture

```
00 Foundation ──┬─ 01 Catalogue ── 02 Part Master ──┬── 06 Classification ──┐
                ├─ 03 Orders ──┬── 05 Order Analysis─┤                      │
                ├─ 04 Sales ───┘                     ├── 07 Model Selection ┤
                ├─ 09 Unit Sales ── 10 UIO Cohorts ──┴── 08 Forecast ───────┤
                │                      └── 11 Targets                       │
                └─ 12 Stock ─────────────────────────────────────────── 13 Policy Engine
                                                                             │
                                                          14 Monthly Order ── 15 FastAPI
```

Every stage is a pure `run(ctx) -> StageResult` registered in a DAG (`src/stages.py`), so a run is reproducible: same inputs, same outputs.

## Repository layout

```
src/
  core/        planning context, stage registry, contracts, settings, errors
  io/          Excel/SAP parsing, Parquet I/O
  ingestion/   versioned source updates and downstream refresh
  catalogue/   PDF catalogue reader and store
  parts/       part master, supersession, behaviour classes
  demand/      orders, sales, order analysis
  forecast/    model selection and forecasting
  parc/        unit sales and UIO cohorts
  inventory/   stock position, policy engine, monthly order
  api/         FastAPI app and routes
  dashboard/   mart builders for the UI
tests/         pytest suite mirroring src/
frontend/      React + Vite dashboard
notebooks/     exploratory notebooks from the first iteration (outputs cleared)
```

## Tech stack

Python 3.12 · uv · pandas · polars · pyarrow · pandera · pydantic-settings · scikit-learn · statsmodels · statsforecast · LightGBM · XGBoost · pdfplumber · PostgreSQL · FastAPI · Typer · pytest · ruff · mypy · React · Vite · TypeScript

## Getting started

```bash
uv sync                                   # install dependencies
cp .env.example .env                      # set paths and database settings
uv run python -m src.cli stages           # list the pipeline DAG
uv run python -m src.cli ingest           # source workbooks -> Parquet (data/raw/, not included)
uv run python -m src.cli run --as-of 2025-12-01
uv run pytest -q

cd frontend && npm install && npm run build && cd ..
uvicorn src.api.main:app --port 8090      # API + dashboard at http://localhost:8090
```

## License

[MIT](LICENSE)
