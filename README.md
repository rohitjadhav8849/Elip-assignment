# Elip AI -- Job Intelligence Platform

A local job-discovery and matching prototype built to explore how resume
intelligence, profile-based matching, and keyword/semantic retrieval can
help candidates discover relevant opportunities.

The application lets a candidate upload and review a resume-derived
profile, browse synthetic job listings, and compare four ranking
approaches: the original profile-based Picks, BM25 keyword retrieval,
semantic retrieval, and hybrid retrieval. The project is a technical
prototype; its ranking scores are for comparing results within each
retrieval mode and are **not hiring probabilities**.

> **Project scope:** This is an independent prototype developed in the
> context of exploring product opportunities for Elip AI. It currently
> uses synthetic job data and local services; it is not represented as
> an officially deployed Elip AI product.

## Main features

-   **Resume intelligence:** Upload a PDF resume and extract structured
    details locally using PyMuPDF and Python parsing.
-   **Review before use:** Review, edit, and confirm extracted candidate
    information before it is saved to the candidate profile.
-   **Personalized job discovery:** Browse job details and personalized
    Picks using the existing deterministic candidate-to-job matching
    score.
-   **Four ranking modes:** Compare Original Picks, BM25, Semantic, and
    Hybrid retrieval on the Picks page.
-   **Keyword retrieval:** BM25 ranks job text against a query assembled
    from available candidate information.
-   **Semantic retrieval:** Sentence Transformers generates query
    embeddings, which are searched against the Qdrant job vector index.
-   **Hybrid retrieval:** Reciprocal Rank Fusion (RRF) combines the BM25
    and semantic ranked lists.
-   **Search preferences:** Save preferred roles, locations, work modes,
    and employment types.

## Tech stack

  Layer                 Technologies
  --------------------- -----------------------------------------------------------
  Frontend              React, Vite, JavaScript, CSS
  Backend               Python, FastAPI, Pydantic Settings, SQLAlchemy 2, Alembic
  Relational database   PostgreSQL
  Vector search         Qdrant
  Keyword retrieval     BM25
  Embeddings            `sentence-transformers/all-MiniLM-L6-v2`
  Resume parsing        PyMuPDF and Python parsing
  Testing               Pytest, SQLite, in-memory Qdrant
  Local services        Docker Compose

## Architecture and request flow

The React frontend communicates with the FastAPI backend. PostgreSQL is
the source of truth for job, candidate-profile, and resume records.
Qdrant is used as a vector search index for job retrieval; it is not the
source of truth.

### Resume processing

1.  A candidate uploads a PDF through the frontend.
2.  FastAPI stores the file in the local `storage/resumes/` directory,
    outside the frontend.
3.  Text is extracted with PyMuPDF and parsed locally in a background
    task.
4.  The candidate reviews, edits, and confirms the extracted information
    before it is used in the profile.

Scanned PDFs are reported as unsupported because OCR is not included.
Resume contents are not sent to an LLM.

### Job retrieval

For BM25, Semantic, and Hybrid retrieval, the backend builds one search
query from available candidate skills, roles, experience, projects, and
work history. Contact details are excluded from this query.

-   **Original Picks:** Uses the existing deterministic candidate-to-job
    matching service and PostgreSQL records.
-   **BM25:** Retrieves job text payloads from Qdrant and calculates
    BM25 scores in the backend.
-   **Semantic:** Embeds the candidate query locally and searches the
    existing Qdrant `jobs` collection.
-   **Hybrid:** Combines the BM25 and semantic ranked lists using
    Reciprocal Rank Fusion (RRF).

Job embeddings are generated from PostgreSQL `searchable_text`. The
Sentence Transformers model files are downloaded and cached locally on
first use; query and job embeddings are then generated locally.

The four modes use different scoring methods and scales. Compare
rankings within a mode rather than comparing raw scores across modes.

## Project structure

``` text
backend/
  alembic/                 Database migrations
  app/
    api/                   FastAPI routes
    core/                  Application settings
    database/              SQLAlchemy session setup
    models/                Job, candidate, and resume models
    schemas/               API request and response schemas
    services/              Matching, retrieval, indexing, and resume parsing
    main.py                FastAPI application
    seed_jobs.py           Synthetic job seeding and indexing
  tests/                   Backend tests and synthetic resume fixtures

frontend/
  src/
    components/            Shared layout and UI components
    pages/                 Chat, Picks, Tracker, Resumes, and Your Search
    services/              Frontend API calls

docker-compose.yml         Local PostgreSQL and Qdrant services
.env.example               Safe example configuration
```

The Chat page is currently a frontend workspace. There is no chatbot or
LLM backend.

## Requirements

-   Windows PowerShell
-   Python 3.11 or newer
-   Node.js and npm
-   Docker Desktop with Docker Compose

## Local setup on Windows

Run commands from the repository root unless a step says otherwise.

### 1. Configure the environment and start data services

Create a local `.env` from the example if one does not already exist:

``` powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
```

The example is for local development. Docker Compose reads
`POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB`; the backend
reads `DATABASE_URL` and `QDRANT_URL` from the same root `.env`.

Keep the PostgreSQL credentials in `DATABASE_URL` consistent with the
`POSTGRES_*` values. Leave `QDRANT_API_KEY` blank for the local Compose
service unless you have configured Qdrant authentication.

Start PostgreSQL and Qdrant:

``` powershell
docker compose up -d postgres qdrant
docker compose ps
```

PostgreSQL is available locally on port `5433`; Qdrant's HTTP API is on
port `6333`. Compose uses named volumes to retain their data. To stop
the services without deleting that data, run:

``` powershell
docker compose down
```

Avoid `docker compose down -v` unless you intend to remove the volumes.

### 2. Install, migrate, and seed the backend

Open a new PowerShell terminal:

``` powershell
Set-Location .\backend
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m alembic upgrade head
python -m app.seed_jobs
```

The seed command creates or updates 300 synthetic jobs in PostgreSQL and
then indexes their searchable text in Qdrant. It uses the same job IDs
when it updates seeded records.

The first indexing run downloads the embedding model if it is not
already cached. To refresh the Qdrant index after job changes made
outside the seed command, run this from `backend/`:

``` powershell
python -m app.index_jobs
```

### 3. Run the backend

From the backend terminal:

``` powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

The API is available at `http://127.0.0.1:8000`; interactive API
documentation is at `http://127.0.0.1:8000/docs`.

-   `GET /health` checks that the API process is running.
-   `GET /ready` reports PostgreSQL and Qdrant availability.

### 4. Run the frontend

Open another PowerShell terminal:

``` powershell
Set-Location .\frontend
npm ci
npm run dev -- --host 127.0.0.1
```

Open `http://127.0.0.1:5173/` in your browser.

## Environment variables

`.env.example` lists the settings recognized by the project. The main
groups are:

-   **PostgreSQL:** `DATABASE_URL` and the Compose `POSTGRES_*` values.
-   **Qdrant:** `QDRANT_URL` and optional `QDRANT_API_KEY`.
-   **Resume storage and limits:** `RESUME_STORAGE_DIR`,
    `RESUME_PROCESSING_STALE_SECONDS`, and the `MAX_RESUME_*` values.
-   **Browser access:** `CORS_ORIGINS`.
-   **Original matching weights:** `MATCH_WEIGHT_*`.

Use your own local `.env`. Do not put real credentials in
`.env.example`, and do not commit `.env`. Resume storage defaults to
`storage/resumes/` and is excluded by `.gitignore`.

## Tests and evaluation

Run the backend tests from `backend/`:

``` powershell
python -m pytest
```

The automated tests use an isolated SQLite database and in-memory Qdrant
for fast coverage. They do not prove that your local PostgreSQL or
Docker Qdrant services are running; use `/ready` to check those
services.

The offline resume evaluation uses only synthetic fixtures:

``` powershell
python -m app.evaluate_resumes
```

Its results describe the included fixtures only and should not be
interpreted as general resume-parsing accuracy.

Build the frontend for production from `frontend/`:

``` powershell
npm run build
```

## Engineering considerations

One deployment constraint encountered during development was the memory
footprint of the embedding model. The model exceeded Render's free-tier
512 MB memory limit, so the semantic and hybrid retrieval demonstration
was moved to the local environment. Running the embedding model locally
also made its resource requirements easier to inspect and control.

No labelled retrieval benchmark has been conducted yet. The four
retrieval modes provide a basis for future evaluation, but the current
project does not claim that one approach is objectively more accurate
than another.

## Current limitations and possible next steps

-   Job listings are synthetic; there is no external job ingestion yet.
-   The current seed command creates or updates 300 synthetic jobs.
-   BM25 currently reads job text payloads from Qdrant and calculates
    scores in the backend. This is straightforward for the demo
    collection but will need a more scalable approach as the index
    grows.
-   Removed jobs are not automatically deleted from Qdrant. Re-run the
    indexer after job updates; deletion synchronization is not
    implemented.
-   Resume extraction does not support OCR for scanned PDFs.
-   The app has one shared candidate profile and no sign-in or per-user
    access control. It is intended for local development, not an
    untrusted network.
-   Resume files and extracted text are stored locally and are not
    encrypted at rest.
-   The Chat page has no assistant service.
-   Job ingestion, authentication, OCR, multi-user support, and a
    labelled retrieval evaluation remain future work.

## Project positioning

This project explores practical approaches to job discovery by bringing
together resume parsing, deterministic profile matching, keyword
retrieval, semantic search, and hybrid ranking in one application. It is
intended as a working prototype for examining the trade-offs between
these approaches, rather than as a production hiring or
candidate-screening system.
