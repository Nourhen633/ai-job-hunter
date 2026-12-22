# AI Job Hunter — Project Plan

> This is the implementation source of truth: scope, architecture decisions, milestones, acceptance criteria, and estimates. The [README](../README.md) is the concise public introduction and current project overview.

## 1. Product goal

Build an AI-assisted job-search automation agent with a dashboard interface. It should help a user:

1. Discover relevant job opportunities from configured, permitted sources.
2. Import, normalize, filter, and organize job data.
3. Compare job requirements with an editable candidate profile.
4. Explain matching results, including strengths, gaps, and uncertainty.
5. Prepare tailored CV content and German or English cover-letter drafts.
6. Track application progress and next actions.
7. Eventually assist with preparing supported online application forms.

**Human control is a core requirement:** the system may prepare information and drafts, but the user reviews them and personally performs the final submission. The first release does not need browser automation or a fully autonomous agent.

## 2. Scope and product workflow

The target end-to-end workflow is:

```mermaid
flowchart TD
    A["Job sources / Manual import"] --> B["Discover and extract"]
    B --> C["Normalize · validate · deduplicate"]
    C --> D[("PostgreSQL storage")]
    P["Candidate profile and preferences"] --> E["Explainable matching"]
    D --> E
    E --> F["Select a job"]
    F --> G["Generate application drafts"]
    P --> G
    G --> H["Dashboard: review and edit"]
    H --> I["User approves content"]
    I --> J["User submits application"]
    J --> K["Track status and next action"]
    K --> H
```

### Pipeline responsibilities

| Stage | Responsibility | Preferred implementation |
|---|---|---|
| Discovery | Find jobs from approved sources or manual input | Source-specific adapters and a manual import endpoint |
| Extraction | Convert source content into structured fields | Parser/adapter with explicit source metadata |
| Normalization | Standardize titles, locations, employment types, and fields | Deterministic Python services |
| Validation | Reject or flag incomplete/invalid records | Pydantic schemas and business rules |
| Deduplication | Detect repeated postings | Stable source IDs where available; normalized URL and similarity as fallback |
| Persistence | Save jobs, profiles, preferences, and applications | SQLAlchemy repositories and PostgreSQL |
| Matching | Compare job requirements with profile facts | Deterministic filters and explainable scoring first; AI extraction as a separately validated step |
| Document drafting | Create job-specific application drafts | LLM service with structured inputs and factuality checks |
| Review and tracking | Show results, edits, approvals, and application status | One dashboard frontend and FastAPI endpoints |
| Submission | Final action on an external application site | User-controlled; no automatic final submission |

### What “agent” means in this project

Use ordinary Python code for predictable tasks such as validation, filtering, database operations, and status changes. Use an LLM for language-heavy tasks such as interpreting job descriptions and drafting text. An agent, if introduced, may select among narrowly scoped, permission-checked tools (for example, `analyze_job` or `draft_cover_letter`). It must not receive an unrestricted tool that submits applications.

## 3. Initial user preferences

The first configuration should support the following example preferences, without hard-coding them into business logic:

- Employment type: Werkstudent.
- Working time: maximum 20 hours per week.
- Location: Darmstadt, Frankfurt am Main, and realistically reachable nearby locations.
- Transport: public transport; no car assumed.
- Fields: software development, backend/full-stack, AI, and cybersecurity.
- Languages: German and English.
- Exclude full-time, freelance, and unrelated roles.

All preferences should be editable by the user.

## 4. Current repository baseline

The following is verified from the current `main` branch source files:

| Area | Current state |
|---|---|
| FastAPI | `backend/main.py` creates the app and exposes a basic root endpoint |
| Database configuration | `backend/database.py` loads `.env` settings and creates a SQLAlchemy engine |
| PostgreSQL connectivity | A simple `SELECT 1` connection test is present |
| ORM foundation | `backend/models.py` defines `User`, `JobOffer`, and `Application` with relationships |
| Dependencies | `requirements.txt` includes FastAPI, SQLAlchemy, psycopg, Streamlit, and related packages |
| Job discovery and import | Not implemented |
| CRUD API for core entities | Not implemented in the inspected `main.py` |
| Matching and AI drafting | Not implemented |
| Dashboard | Not implemented |
| Automated test suite | Not yet established in the inspected project files |

This is a source-level baseline, not a claim that every local development environment is configured identically. Re-check the code before each implementation milestone.

## 5. Architecture direction

Keep the current Python backend and PostgreSQL foundation. Grow the application in small layers:

```text
Frontend (decision pending: Streamlit OR React + TypeScript)
                 |
             FastAPI
                 |
       API routes / schemas
                 |
        Application services
       /         |          \
 Job pipeline  Matching   Document drafting
       \         |          /
          Repositories
                 |
             SQLAlchemy
                 |
             PostgreSQL

External job sources and LLM provider connect through isolated adapters/services.
```

### Technology decisions

| Technology | Purpose | Decision |
|---|---|---|
| Python | Main application language and workflow implementation | Keep |
| FastAPI | HTTP API consumed by the frontend | Keep |
| Pydantic | Validate request/response data and structured integration output | Use |
| PostgreSQL | Persistent relational data | Keep |
| SQLAlchemy | ORM, queries, and transactions | Keep |
| psycopg | PostgreSQL driver | Keep |
| python-dotenv | Load local environment configuration | Keep for local development |
| Alembic | Versioned database schema migrations | Add before schema changes accumulate |
| LLM API | Job-description understanding and application-document drafting | Add behind a provider-independent service |
| Streamlit | Fast Python dashboard | Option A for a quick MVP |
| React + TypeScript | More customizable web dashboard | Option B for a richer frontend |
| pytest + httpx | Unit, integration, and API tests | Add early |
| Playwright | Browser automation and form preparation | Later phase only |
| Docker / Compose | Reproducible local services | Add when useful, not as a prerequisite |
| GitHub Actions | Automated checks on pushes and pull requests | Add after tests exist |

### Frontend decision — do not build both

Choose one option after the backend API contract and first dashboard requirements are clear:

- **Streamlit:** quickest route to a working Python dashboard; suitable for an MVP and lower frontend overhead.
- **React + TypeScript:** more control over interaction design and a stronger separate frontend engineering exercise; requires maintaining a second application and API client.

Record the selected option here when the decision is made. Until then, the frontend remains undecided. The presence of Streamlit in `requirements.txt` alone does not mean a dashboard has been implemented or that the choice is final.

### Suggested backend structure (evolve incrementally)

Do not create all folders at once. Introduce them when the relevant milestone needs them.

```text
backend/
├── main.py                 # FastAPI app creation
├── database.py             # Engine, Base, session configuration
├── models.py               # SQLAlchemy table models (can later be split)
├── schemas/                # Pydantic request/response schemas
├── api/                    # HTTP route modules
├── services/               # Business workflows and pipelines
├── repositories/           # Database access (if query complexity warrants it)
└── integrations/           # Job-source and LLM adapters
tests/
```

Keep route handlers thin: validate input, call a service, and return a response. Keep business logic testable outside HTTP routes.

## 6. Data and domain model

The initial ORM models are a starting point, not the final schema. Evolve them only when a feature requires it.

### Initial entities

- **User:** identity and profile reference.
- **JobOffer:** company, title, location, description, source URL, and discovery metadata.
- **Application:** association between a user and a job, status, notes, and relevant dates.

### Likely additions as features are implemented

- Candidate profile details and structured skills.
- Search preferences and location/working-time constraints.
- Job-source identifiers and normalized fields for deduplication.
- Match result, matched requirements, missing requirements, and explanation.
- Generated document metadata and version history.
- Application events, review state, and next-action date.

Avoid storing a large amount of structured information in a single free-text field when it needs to be filtered or queried. Decide how CV files are stored before implementing uploads; never commit personal CVs to the repository.

## 7. Implementation milestones

Estimates are approximate focused development hours for a student working incrementally with AI coding assistance. They include learning and debugging but can change after the code audit.

| # | Milestone | Main deliverable | Estimate |
|---:|---|---|---:|
| 0 | Repository audit and setup | Verified code inventory, clean local setup, architecture decisions | 3–5 h |
| 1 | Backend foundation | Configuration, database session lifecycle, clear API/service boundaries, error handling | 6–10 h |
| 2 | Profile and job management | Pydantic schemas, CRUD endpoints, database constraints, initial migrations | 8–14 h |
| 3 | Job import pipeline | Manual import plus first permitted source, normalization, validation, deduplication | 8–14 h |
| 4 | Explainable matching | Configurable filters, requirement comparison, score and reasons | 8–12 h |
| 5 | AI-assisted document drafting | Replaceable LLM integration, grounded prompts, draft storage and review | 10–16 h |
| 6 | Application tracking and dashboard | Status workflow, notes, search/filter UI, user review | 10–18 h |
| 7 | Quality and portfolio release | Automated tests, security review, demo data, documentation, CI | 10–16 h |
| 8 | Browser-assisted form preparation (optional) | Playwright proof of concept with preview and human handoff | 12–20 h |

**Estimated first portfolio release (milestones 0–7): 63–105 hours.**  
**Including optional browser preparation: 75–125 hours.**

The estimate is a planning range, not a deadline. Build the reliable core before adding browser automation.

## 8. Milestone acceptance criteria

A milestone is complete when its behavior can be demonstrated and its important paths are tested.

### Milestone 1 — backend foundation
- Application starts using documented commands.
- Configuration and secrets are not hard-coded.
- Database sessions are opened and closed safely.
- API routes delegate to services rather than containing all business logic.
- Errors are returned consistently and do not expose credentials.

### Milestone 2 — profile and job management
- User/profile and job data can be created, read, updated, and deleted where appropriate.
- Invalid input receives useful validation errors.
- Database relationships and constraints are tested.
- Schema changes can be reproduced using migrations.

### Milestone 3 — job import
- A user can add a job manually.
- At least one permitted source can be imported.
- Required fields are validated and normalized.
- Duplicate postings are detected without silently discarding meaningful differences.
- Source URL and discovery metadata are retained.

### Milestone 4 — matching
- Required and preferred criteria are distinguished.
- User preferences are applied consistently.
- The result explains matches, gaps, and unknown information.
- A score is clearly described as an estimate, not a hiring prediction.

### Milestone 5 — document drafting
- Drafts use only profile facts supplied or approved by the user.
- Missing facts are flagged rather than invented.
- The user can review and edit a draft.
- Provider errors and malformed model output are handled safely.

### Milestone 6 — tracking and dashboard
- The user can inspect saved opportunities and match results.
- Application statuses are explicit and editable.
- A job is not marked as submitted unless the user confirms submission.
- The frontend uses the documented API contract.

### Milestone 7 — portfolio release
- Important business logic and API routes have automated tests.
- A clean local setup is documented.
- Demo data contains no private information.
- Secrets and personal documents are excluded from version control.
- The README accurately distinguishes implemented from planned features.

### Milestone 8 — optional browser preparation
- Only a user-selected application is opened.
- Supported form fields are filled from user-approved data.
- The user sees a preview and can correct every value.
- Automation stops before the final Submit action.
- CAPTCHA, MFA, anti-bot controls, and website restrictions are not bypassed.

## 9. Security, privacy, and reliability requirements

These requirements apply throughout development:

- Store secrets in environment variables; commit only a placeholder `.env.example`.
- Exclude CVs, personal documents, tokens, cookies, and local database dumps from Git.
- Minimize personal data stored and logged.
- Never invent profile facts or application claims.
- Validate and constrain external input, including job descriptions and URLs.
- Treat external job-page text as untrusted input; do not allow it to override system rules or tool permissions.
- Keep LLM tools narrowly scoped and permission-checked.
- Respect source terms, rate limits, and access restrictions.
- Never bypass CAPTCHA, MFA, or anti-bot protections.
- Require explicit user review for sensitive declarations and all final application submissions.
- Handle source failures, malformed records, duplicate data, and LLM failures without corrupting stored data.

## 10. Working method with an AI coding assistant

Use this agreement whenever working in the IDE:

1. Inspect the existing files before proposing changes.
2. Explain the goal and affected files before significant edits.
3. Work in small, reviewable milestones.
4. Explain new concepts in beginner-friendly language; do not provide unexplained code.
5. Add comments/docstrings where they clarify intent, not as noise.
6. Add tests for important behavior and explain how to run them.
7. Do not introduce a dependency without explaining why it is needed.
8. Do not delete files, rewrite large sections, push commits, or make destructive Git changes without approval.
9. Update the README when implemented behavior changes; update this plan when scope or architecture decisions change.
10. After each milestone, summarize what changed, what was tested, and what remains.

### Reusable IDE prompt

```text
You are helping me develop my existing AI Job Hunter repository.

Before changing anything:
1. Inspect the relevant project files and current Git state.
2. Compare the implementation with the milestone in docs/project-plan.md.
3. Tell me what is already implemented, what is missing, and which files you propose to change.
4. Wait for my approval before making significant changes.

Work in small steps. I am a Computer Science Bachelor student and want to understand the implementation. Explain concepts and design decisions clearly, document meaningful code, and add tests for important behavior.

Preserve the existing architecture unless you explain why a change is needed. Avoid unnecessary dependencies and overengineering. Never expose secrets or personal documents. Never invent candidate facts. Never bypass website protections or submit an application automatically. I must review and perform the final submission myself.

After an approved change, explain the files changed, the behavior added, the tests run, and the next step. Do not push commits or make destructive Git changes without my approval.
```

## 11. First next steps

1. Confirm this plan against the local working tree and the latest GitHub branch.
2. Check that the local `.env` is ignored and add a safe `.env.example`.
3. Establish a repeatable test setup.
4. Implement database session management and the first small API feature.
5. Update the README only when the implementation changes.

**Keep this plan as the detailed implementation reference.** The README should remain shorter and focus on explaining the product and its verified current state.
