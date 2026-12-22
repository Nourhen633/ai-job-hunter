# AI Job Hunter

**An AI-powered job-search automation agent with a dashboard interface.**

AI Job Hunter is a personal software project that aims to reduce repetitive work in the job-search process. It will collect relevant opportunities, organize job data, compare job requirements with a candidate profile, prepare tailored application documents, and help track applications.

The project combines deterministic software pipelines with AI where language understanding or text generation is useful. It is not intended to submit applications autonomously: the user reviews the content and remains responsible for the final submission.

> **Project status: Early development**
>
> The current repository contains the initial FastAPI application, PostgreSQL connection configuration, and SQLAlchemy models for users, job offers, and applications. The end-to-end job-search workflow, matching, document generation, and dashboard are not implemented yet.

## How it is intended to work

The following diagram describes the target workflow, not a claim that every stage is already implemented.

```mermaid
flowchart TD
    A["1. Job discovery<br/>Scheduled or manual search"] --> B["2. Extract and normalize<br/>Validate · clean · deduplicate"]
    B --> C[("3. PostgreSQL<br/>Jobs · profile · preferences")]
    C --> D["4. Job matching<br/>Compare · score · explain"]
    D --> E["5. Application preparation<br/>Tailored CV content · cover-letter draft"]
    E --> F["6. Dashboard and review<br/>Edit · approve · track"]
    F --> G["7. User-controlled submission<br/>User reviews and clicks Submit"]

    H["Candidate profile and preferences"] --> D
    H --> E
    C --> F
```

### Pipeline stages

1. **Job discovery:** Find opportunities through configured, permitted sources or a manual import.
2. **Data processing:** Extract relevant fields, normalize formats, validate records, and detect duplicates.
3. **Storage:** Save jobs and candidate information in PostgreSQL.
4. **Matching:** Compare job requirements with the candidate profile and provide an explainable match estimate.
5. **Application preparation:** Draft tailored application content using only verified profile information.
6. **Dashboard and review:** Let the user inspect opportunities, edit drafts, and track application progress.
7. **Submission:** Keep the final decision and submission action with the user.

## Core capabilities planned

- **Job discovery and organization** — collect, import, filter, and save job opportunities.
- **AI-assisted job analysis** — extract required and preferred skills and explain how they compare with a candidate profile.
- **Explainable matching** — show matched criteria, gaps, and uncertainty rather than presenting a score as a hiring guarantee.
- **Application document drafting** — prepare tailored CV content and cover-letter drafts in German or English.
- **Application tracking** — organize statuses, dates, notes, and document versions.
- **Dashboard** — provide one place to review new opportunities and ongoing applications.
- **Browser-assisted form preparation (later phase)** — optionally prepare supported form fields for review, but never perform the final submission.

## Technology

| Technology | Role | Current status |
|---|---|---|
| Python | Main backend language and workflow implementation | In use |
| FastAPI | HTTP API for the application | Initial app and root endpoint exist |
| PostgreSQL | Persistent relational data storage | Connection configured and tested locally |
| SQLAlchemy | Database engine and ORM models | Engine and initial models exist |
| Pydantic | Request/response data validation through FastAPI | Available through FastAPI; dedicated schemas are future work |
| python-dotenv | Load local configuration from `.env` | In use |
| psycopg | PostgreSQL driver | In use |
| Streamlit | Possible Python dashboard frontend | Dependency is present; dashboard is not implemented |
| LLM integration | Requirement analysis and application-document drafting | Planned |
| pytest / httpx | Automated backend and API tests | Planned |
| Alembic | Versioned database schema migrations | Planned |
| Playwright | Later browser-assisted form preparation | Optional future phase |

The frontend choice is not final. The project plan explains the trade-off between a quick Streamlit prototype and a more customizable React + TypeScript frontend. We should choose one before implementing the dashboard, not build both.

## Current implementation

The repository currently provides the foundation:

- `backend/main.py` creates the FastAPI application and exposes a basic health/welcome endpoint.
- `backend/database.py` loads database configuration, creates a SQLAlchemy engine, and includes a PostgreSQL connection test.
- `backend/models.py` defines the initial `User`, `JobOffer`, and `Application` ORM models and their relationships.
- `requirements.txt` lists the current Python dependencies.

These models describe the intended initial data structure. They should not be confused with a completed job-management API or a finished application workflow.

## Getting started

### Requirements

- Python (use a version compatible with the dependencies in `requirements.txt`)
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Nourhen633/ai-job-hunter.git
cd ai-job-hunter
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure the database

Create a local `.env` file in the project root:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ai_job_hunter
DB_USER=postgres
DB_PASSWORD=your_local_password
```

Create the PostgreSQL database separately if it does not exist yet. Replace the example values with your local configuration.

**Never commit `.env`, passwords, CVs, or private application documents.** A future `.env.example` should contain placeholders only.

### 5. Start the API

Run from the repository root:

```powershell
python -m uvicorn backend.main:app --reload
```

- API root: http://127.0.0.1:8000/
- Interactive API documentation: http://127.0.0.1:8000/docs

At this stage, the root endpoint is a basic backend check. The planned job-management endpoints are not available yet.

## Development roadmap

The detailed implementation sequence, architecture decisions, safeguards, and effort estimates are maintained in [docs/project-plan.md](docs/project-plan.md).

High-level milestones:

- [x] Create the initial Python project and virtual environment.
- [x] Configure PostgreSQL connectivity.
- [x] Define initial SQLAlchemy models and relationships.
- [x] Create the initial FastAPI app and test its root endpoint.
- [ ] Add database session management and API schemas.
- [ ] Implement and test job/profile CRUD operations.
- [ ] Build job import, normalization, filtering, and deduplication.
- [ ] Implement explainable job matching.
- [ ] Add grounded AI-assisted document drafting.
- [ ] Build application tracking and the dashboard.
- [ ] Add automated tests, security checks, and release documentation.
- [ ] Consider browser-assisted form preparation as a separate later milestone.

## Privacy, security, and human control

- Keep credentials in environment variables and out of version control.
- Keep CVs and personal application documents out of the public repository.
- Do not invent skills, qualifications, grades, experience, or language levels.
- Treat AI-generated match scores as estimates and explain their limitations.
- Ground application drafts in user-provided or user-approved information.
- Respect job-source terms, access restrictions, rate limits, and applicable website rules.
- Never bypass CAPTCHA, MFA, or anti-bot protections.
- Never click the final **Submit** button or submit an application automatically.
- Ask for explicit user confirmation before making sensitive declarations.

## Learning goals

This project is also a practical way to develop skills in backend engineering, REST API design, relational database modeling, data processing, AI integration, testing, security, and maintainable software architecture.

## Author

Developed by **Nourhen Abid** as a personal learning and portfolio project.

---

For implementation details and the step-by-step plan, see **[PROJECT PLAN](docs/project-plan.md)**.
