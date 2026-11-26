# Automated Data Processing System Using Python, SQL and Azure Data Lake

A full-stack data engineering demo built for a B.Tech Summer Internship Project (SIP) report. It
ingests raw CSV files, runs them through an ETL pipeline (extract, transform, validate, load),
stores artifacts in an Azure Data Lake Gen2-style storage layer (with a transparent local-disk
fallback), persists structured results in SQL, and surfaces everything through a FastAPI backend
and a React dashboard.

## Features

- CSV upload and ingestion via a REST API
- ETL pipeline with discrete, trackable stages: Extract -> Transform -> Validate -> Load
- Automatic data-quality checks: duplicate detection, missing values, malformed dates,
  type/format errors, malformed emails, inconsistent casing standardization
- Background ETL job execution with live status/progress polling
- Pluggable storage abstraction: Azure Data Lake Gen2 in production, local disk in development,
  selected automatically based on configuration
- SQL persistence (SQLite by default, Postgres-ready) for uploaded files, processed records,
  job runs, validation errors, processing logs, and storage metadata
- React + Vite + Tailwind dashboard: Data Sources, ETL Pipeline, Data Quality, Data Explorer,
  Analytics, Cloud Storage, Reports, Settings pages
- Downloadable processing reports
- Sample/synthetic data generator for demoing the pipeline end-to-end

## Folder Structure

```
automated-data-processing-system/
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPI app entrypoint
│   │   ├── config.py                # Settings (env-driven)
│   │   ├── database.py              # SQLAlchemy engine/session setup
│   │   ├── models/                  # SQLAlchemy ORM models (6 tables)
│   │   │   ├── uploaded_file.py
│   │   │   ├── processed_record.py
│   │   │   ├── etl_job.py
│   │   │   ├── validation_error.py
│   │   │   ├── processing_log.py
│   │   │   └── storage_metadata.py
│   │   ├── storage/                 # Storage abstraction layer
│   │   │   ├── base.py              # Abstract storage interface
│   │   │   ├── local_storage.py     # Local-disk implementation
│   │   │   ├── azure_storage.py     # Azure Data Lake Gen2 implementation
│   │   │   └── factory.py           # Picks implementation from config
│   │   └── ...                      # api routes, etl pipeline, services
│   ├── alembic/                     # DB migrations
│   ├── tests/                       # pytest test suite
│   ├── requirements.txt
│   └── app.db                       # SQLite file (auto-created, git-ignored)
├── frontend/
│   ├── src/
│   │   ├── pages/                   # Data Sources, ETL Pipeline, Data Quality, ...
│   │   ├── components/, layouts/, charts/
│   │   ├── hooks/                   # useApi, usePolling
│   │   └── services/                # API client modules per feature
│   ├── index.html, vite.config.js, tailwind.config.js
│   └── package.json
├── storage/                         # Local-disk storage fallback (git-ignored contents)
│   ├── raw/                         # Uploaded source files
│   ├── processed/                   # Cleaned/transformed output
│   ├── rejected/                    # Rows/files that failed validation
│   └── reports/                     # Generated report artifacts
├── reports/                         # Exported report files (git-ignored contents)
├── sample_data/
│   └── generate_sample_data.py      # Synthetic "dirty" dataset generator
├── README.md
├── ARCHITECTURE.md
├── SIP_DEMO_GUIDE.md
├── VIVA_QA.md
└── .gitignore
```

## Backend Setup (Windows PowerShell)

```powershell
cd backend
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

The API will be available at `http://127.0.0.1:8000` (interactive docs at `/docs`).

## Frontend Setup

```powershell
cd frontend
npm install
npm run dev
```

The dashboard runs at `http://127.0.0.1:5173` by default and talks to the backend on port 8000.

## Database Configuration

By default, **no configuration is required**. If the `DATABASE_URL` environment variable is not
set, the backend automatically uses a zero-config local SQLite database at `backend/app.db`,
created on first run.

To point at Postgres instead, set an environment variable before starting the backend, e.g. in
`backend/.env`:

```
DATABASE_URL=postgresql+psycopg2://<user>:<password>@<host>:5432/<database>
```

The SQLAlchemy engine/session code reads this value at startup and transparently switches
dialects — no code changes needed.

## Storage Configuration (Local vs. Azure Data Lake)

By default, if no Azure credentials are configured, the storage abstraction layer falls back to
the local `storage/` folder (`raw/`, `processed/`, `rejected/`, `reports/` subfolders) so the app
runs fully offline with zero setup.

To use a real Azure Data Lake Gen2 account, set the following environment variables (e.g. in
`backend/.env`):

```
AZURE_STORAGE_CONNECTION_STRING=<your connection string>
AZURE_STORAGE_CONTAINER=<your container / filesystem name>
```

When these are present, the storage factory (`backend/app/storage/factory.py`) selects the Azure
Data Lake implementation instead of the local-disk implementation; application code elsewhere is
unaffected because both implementations satisfy the same storage interface.

## Generating Sample Data

A synthetic "orders/transactions" dataset with deliberately injected data-quality issues
(duplicates, missing values, bad dates, bad amounts, malformed emails, inconsistent casing) is
provided to demo the ETL and data-quality features:

```powershell
cd sample_data
python generate_sample_data.py
```

This produces `sample_data/orders_sample.csv` (1000+ rows, deterministic via a fixed random
seed) and prints a summary of how many rows of each issue type were injected. Upload this file
on the Data Sources page to exercise the full pipeline.

## Running Tests

Backend tests (pytest):

```powershell
cd backend
venv\Scripts\Activate.ps1
pytest
```

Frontend production build (verifies the app compiles cleanly):

```powershell
cd frontend
npm run build
```
