# AI Job Hunter — Project Plan

> Working document for evolving the existing repository. This plan is intended to be used with an AI coding assistant inside the IDE. It describes the intended product, constraints, recommended architecture, implementation sequence, and rough effort estimates.

## 1. Project context

**Repository:** [Nourhen633/ai-job-hunter](https://github.com/Nourhen633/ai-job-hunter)

The project already exists. The goal is to improve and extend this codebase incrementally, not to create a new repository or replace the project with an unrelated implementation.

The repository has been described as an early-stage Python project using:

- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Pydantic

The current repository overview includes `backend/main.py`, `backend/database.py`, and `backend/models.py`, along with a root `README.md` and `requirements.txt`. The README describes database connectivity and initial tables as started, while several product features remain planned. This is a high-level inventory, not a complete code audit; inspect the actual files before making implementation decisions.

## 2. Product vision

Build an AI-assisted job-search and application-preparation platform that helps a student:

1. Discover relevant job opportunities.
2. Filter jobs according to personal requirements.
3. Compare each job description with a truthful candidate profile and CV.
4. Explain why a job is or is not a good match.
5. Draft a tailored German or English cover letter (`Anschreiben`).
6. Track applications and their status.
7. Eventually prepare application forms in a browser, while leaving the final review and submission to the user.

The product should reduce repetitive work without making application decisions or submitting applications autonomously.


## 2A. Intended user experience: a daily job-search dashboard

The product is a dashboard-first web application, not primarily a chatbot. The user opens it each day and sees newly discovered opportunities and the status of work already prepared.

A typical daily flow is:

1. A scheduled job-discovery task checks configured, permitted job sources.
2. New postings are extracted, normalized, validated, and checked for duplicates.
3. Jobs are saved with their source URL and the date they were discovered.
4. Matching evaluates each job against the user's editable profile and preferences.
5. Suitable jobs appear in the dashboard, with an explanation of matched requirements, missing requirements, and uncertainty.
6. For a selected job, the system prepares a tailored CV version and motivation-letter draft using only verified profile information.
7. Where a website permits it, a later browser-assistance feature may fill supported form fields and show a preview.
8. The user reviews and corrects all information and personally clicks the final Submit button.

The dashboard should make the status visible: newly found, needs review, documents drafted, form preparation available, submitted by user, interview, rejected, or offer. These statuses must not imply that an application was submitted unless the user confirms it.

The product can include a manual “Find jobs now” action as well as scheduled discovery. A dashboard is the main interface; a chat interface is optional and not required for the first release.

## 2B. Processing pipelines and agent responsibilities

Use deterministic application code for predictable steps and AI only where language understanding or generation is useful.

- **Job discovery pipeline:** fetch permitted sources → extract fields → normalize → validate → deduplicate → store.
- **Matching pipeline:** load job and candidate profile → compare required/preferred criteria → calculate an explainable estimate → store reasons and uncertainties.
- **Document pipeline:** load approved profile facts and selected job → generate a tailored draft → validate factual claims → save a version for user review.
- **Browser-preparation workflow (later):** open a user-selected application page → identify supported fields → propose/fill values → show a preview → hand control back to the user before submission.

An AI agent may choose among narrowly scoped tools, such as analyze_job, explain_match, or draft_cover_letter. It must not have an unrestricted ability to submit applications. The first release does not require an autonomous agent; reliable pipelines are the foundation.

## 5A. Technology guide: what each technology is for

This section explains the technologies mentioned in this plan. A technology is a tool, not a feature by itself; add it only when the project needs the capability.

| Technology | What it is used for in AI Job Hunter | When / why to use it |
|---|---|---|
| **Python** | Main backend programming language. Implements job collection, matching, document workflows, and integrations. | Keep it because the existing backend is Python. |
| **FastAPI** | Web framework that exposes HTTP API endpoints to the dashboard and other clients. It validates requests and returns responses. | Use it as the thin API layer; keep business logic in services. |
| **Pydantic** | Defines and validates the shape and types of incoming and outgoing data, such as job preferences and job records. | Use it at API boundaries and for structured data returned by integrations. |
| **PostgreSQL** | Relational database that persistently stores profiles, jobs, preferences, generated document metadata, and application statuses. | Use it for durable structured data; do not store secrets or raw private CV files in public Git. |
| **SQLAlchemy** | Python database toolkit/ORM. Maps Python objects to database tables and performs queries and transactions. | Keep it for database access; avoid putting SQL queries in API route handlers. |
| **Alembic** | Database migration tool. Records and applies controlled schema changes as tables and columns evolve. | Introduce before the database schema changes frequently or is shared. |
| **LLM API** | Provides language understanding and generation: extracting requirements, explaining matches, and drafting tailored letters. | Use behind a provider-independent service interface; validate its output and factual claims. |
| **Agent tools / function calling** | Lets an LLM request specific application functions, such as analyzing a job or drafting a letter. | Add after reliable functions exist. Expose only narrow, permission-checked tools. |
| **Streamlit** | Python framework for quickly building a simple interactive dashboard without a separate JavaScript frontend. | Good for a fast prototype; less flexible for a polished, complex product UI. |
| **React** | JavaScript library for building interactive frontend components and dashboard screens. | Choose for a richer, more customizable web interface. |
| **TypeScript** | JavaScript with static types; helps catch frontend data and interface mistakes during development. | Use with React to make API data contracts clearer and safer. |
| **Playwright** | Browser automation and testing framework. Can navigate pages, inspect forms, and fill supported fields. | Later phase only; respect site rules and stop before final submission. |
| **pytest** | Python testing framework for unit and integration tests. | Test matching rules, services, validation, and API behavior. |
| **FastAPI TestClient / httpx** | Tools for sending HTTP requests to the API in automated tests. | Test endpoints and expected responses without manually opening the UI. |
| **Docker** | Packages an application and its runtime dependencies into a reproducible container. | Add when local setup differs across machines or deployment requires it. |
| **Docker Compose** | Runs multiple local services together, for example the API and PostgreSQL database. | Useful for one-command local development when the project has multiple services. |
| **GitHub Actions** | CI automation that can install dependencies and run tests/checks when code is pushed or a pull request is opened. | Add once basic tests exist; it catches regressions early. |
| **Background worker** | Separate process that runs longer tasks outside the immediate API request, such as source collection or document generation. | Add when tasks take too long for a normal request/response cycle. |
| **Scheduler** | Starts recurring tasks at defined times, such as daily job discovery. | Add for the daily dashboard workflow; keep manual “run now” as a fallback. |
| **Logging** | Records operational events and errors to help diagnose failures. | Avoid logging CV contents, credentials, or unnecessary personal data. |
| **Environment variables / .env** | Supplies configuration and secrets at runtime without hard-coding them in source code. | Keep real .env files out of Git; commit only a placeholder .env.example. |
| **REST API / HTTP** | Standard request/response communication between the frontend, backend, and supported external services. | Use clear endpoint contracts and appropriate status codes. |

### Recommended frontend decision

The current plan deliberately leaves the frontend choice open until the repository audit and user approval. Choose **Streamlit** if the immediate goal is a working prototype with minimal frontend complexity. Choose **React + TypeScript** if the goal is a polished dashboard with richer interactions and the user is willing to maintain a separate frontend. Do not build both initially.

### Important architecture vocabulary

- **API route:** the HTTP entry point that receives a request; it should delegate work rather than contain the whole workflow.
- **Service:** a Python module/class that owns a business capability, such as job matching.
- **Pipeline:** a defined sequence of processing steps with explicit inputs, outputs, and error handling.
- **Agent:** an LLM-driven component that can select among approved tools within defined limits; it is not synonymous with every automation.
- **Background task:** work performed outside the immediate web request so the dashboard remains responsive.
- **Human-in-the-loop:** a required user review/approval step before consequential actions, especially application submission.

## 3. Initial target-job filters

Make filters configurable rather than hard-coding them into business logic. The initial example profile is:

- Employment type: Werkstudent only.
- Working time: maximum 20 hours per week.
- Location: Darmstadt, Frankfurt am Main, and realistically reachable nearby locations.
- Transport: public transport; assume no car.
- Fields: software development, backend/full-stack engineering, AI, and cybersecurity.
- Languages: German and English.
- Exclude full-time roles, freelance work, and unrelated jobs.

The user must be able to edit these preferences later.

## 4. Core features

### 4.1 Job discovery and import

- Start with reliable, permitted sources such as company career pages, university/job-board feeds, and supported public job APIs.
- Allow manual import using a job URL or pasted job description.
- Store source URL, company, role title, location, employment type, working hours (when known), description, date found, and source metadata.
- Detect likely duplicates.
- Do not assume that scraping a website is permitted. Respect terms of service, robots rules, rate limits, and access restrictions.

### 4.2 Candidate profile

- Store editable education, skills, projects, experience, languages, availability, and preferences.
- Allow the user to provide a CV and optionally other application documents.
- Treat uploaded CV information as the source of truth.
- Do not invent qualifications, work experience, language levels, grades, or achievements.
- Keep personal documents and profile data private; never commit them to Git.

### 4.3 Explainable job matching

- Compare job requirements with the candidate profile.
- Show a match score only as an estimate, not as a guarantee of getting an interview.
- Explain matched skills, missing requirements, location/working-time compatibility, and uncertainties.
- Distinguish required qualifications from optional or preferred ones.
- Let the user correct inaccurate profile or matching information.

### 4.4 AI-assisted application documents

- Generate a tailored cover-letter draft in German or English.
- Ground every factual claim in the candidate profile, CV, or user-approved information.
- Highlight missing information instead of filling gaps with invented claims.
- Let the user edit and approve the draft before using it.
- Keep an interface/provider abstraction so the LLM provider can be changed without rewriting the application.

### 4.5 Application tracking

- Track saved, planned, in-progress, submitted, interview, rejected, and offer states (the exact statuses can be refined).
- Store application date, job link, document versions, notes, and next action.
- Provide a simple dashboard and search/filter controls.

### 4.6 Browser-assisted form preparation — later milestone

- Consider Playwright only after job data, profile data, document generation, and tracking are reliable.
- Browser automation may help open a user-selected application page and prepare supported fields.
- Show the user what will be entered and allow review/correction.
- Stop before the final **Submit** action. The user must review declarations and click Submit themselves.
- Never bypass CAPTCHA, MFA, anti-bot controls, or website restrictions.
- Never make legal, work-authorization, salary, diversity, or other declarations on the user's behalf without explicit confirmation.
- Do not store website passwords or session cookies in the project database.

## 5. Recommended technical direction

Keep the existing technologies where they are working. Avoid adding complexity before there is a clear need.

| Area | Recommendation | Why |
|---|---|---|
| Backend API | Python + FastAPI | Already part of the project; typed API and automatic API documentation |
| Data validation | Pydantic | API request/response validation |
| Database | PostgreSQL | Relational storage for jobs, profiles, and applications |
| ORM | SQLAlchemy | Already part of the project |
| Schema migrations | Alembic | Version and safely evolve database schema |
| AI integration | Provider interface/service layer | Keep provider-specific code separate and replaceable |
| Frontend | Choose one: Streamlit for a fast prototype, or React + TypeScript for a richer portfolio UI | Avoid building two frontends at the start |
| Browser automation | Playwright, in a later phase | Form preparation after the core workflow is stable |
| Testing | pytest + FastAPI TestClient/httpx | Test API and business logic |
| Packaging | Docker / Docker Compose when useful | Reproducible local development |
| CI | GitHub Actions | Run tests and basic checks automatically |

### Architecture principles

- Keep API routes, business logic/services, database access/models, and external integrations separated.
- Keep secrets in environment variables; provide a safe `.env.example` with placeholders.
- Add database migrations before schema changes become difficult to manage.
- Use small, testable functions and clear types.
- Add logging without logging CV contents, secrets, or unnecessary personal data.
- Prefer deterministic matching rules first; add semantic/LLM-assisted matching as a separately testable enhancement.
- Document setup, environment variables, migrations, tests, and common commands in the README.

## 6. Copy/paste prompt for the AI coding assistant in the IDE

Use the following prompt in the AI assistant while the existing repository is open:

---

You are helping me develop my existing GitHub project **AI Job Hunter**. Work inside the repository that is already open in the IDE.

### Important: inspect before changing anything

1. Inspect the complete current project structure and read the relevant source files, README, dependency files, and configuration.
2. Identify what is already implemented and what is only described as planned.
3. Do not assume that the current code matches this plan.
4. Do not create a new repository, replace the project with a new template, or perform a broad rewrite.
5. Do not edit files in the first response. First give me an audit and wait for my approval.

### Product goal

Help me build an AI-assisted job-search and application-preparation platform. It should find relevant Werkstudent opportunities, compare them with my profile/CV, explain the match, draft tailored German or English cover letters, and track applications. In a later phase it may help prepare supported application forms in a browser, but it must stop before the final Submit action so that I can review everything and submit myself.

### Initial job preferences

Make these settings configurable:

- Werkstudent positions only.
- Maximum 20 hours per week.
- Darmstadt, Frankfurt am Main, and nearby locations realistically reachable by public transport.
- Software development, backend/full-stack, AI, and cybersecurity.
- German- or English-language roles.
- Exclude full-time, freelance, and unrelated jobs.

### Existing technology direction

The project already uses or plans to use Python, FastAPI, PostgreSQL, SQLAlchemy, and Pydantic. Preserve and improve these where appropriate. Consider Alembic for migrations, pytest and httpx for tests, a replaceable LLM-provider interface, and Playwright only for a later browser-preparation phase.

For the frontend, recommend either Streamlit for a quick prototype or React with TypeScript for a more substantial UI. Explain the trade-offs and recommend one; do not build both at the beginning.

### Required behavior and safeguards

- Never invent skills, qualifications, grades, experience, language levels, or achievements.
- Base generated application documents on information I provided or explicitly approved.
- Explain matching results and uncertainties; do not present a score as a hiring guarantee.
- Protect CVs and personal data. Never commit secrets, CVs, or private application documents to Git.
- Never bypass CAPTCHA, MFA, anti-bot protections, or website terms.
- Never click the final Submit button or submit an application automatically.
- Ask me before making legal, work-authorization, salary, or other sensitive declarations.
- Do not push commits, delete files, overwrite major parts of the project, or make destructive Git changes without my approval.

### How to work with me

I am a Computer Science Bachelor student and want to understand the implementation, not just receive code. Explain new concepts in clear, beginner-friendly language. Work in small milestones. Before significant changes, explain what you plan to change and why. Add comments where they genuinely help, tests for important behavior, and update documentation as features are added. Avoid unnecessary dependencies and overengineering.

### Your first task — audit only

Return:

1. A concise summary of the current architecture and project structure.
2. What is already implemented, with references to the actual files and code you inspected.
3. What is incomplete, missing, or risky.
4. Recommended architecture and frontend choice, with reasons.
5. A prioritized milestone plan with dependencies.
6. Rough development-time estimates for each milestone and for the complete project.
7. The first small implementation task you recommend.

Do not modify any files yet. Wait for my approval after presenting the audit and plan.

---

## 7. Development roadmap and rough effort estimates

These are planning estimates for a student building the project incrementally, with AI coding assistance. Actual effort depends on the state of the existing code, debugging, UI scope, and the number of job sources.

| Milestone | Scope | Estimate |
|---|---|---:|
| 0. Repository audit | Inspect existing code, identify gaps, agree on architecture | 3–5 hours |
| 1. Backend foundation | Clean separation of routes/services/data access, configuration, error handling | 6–10 hours |
| 2. Candidate profile and job database | Profile/job models, validation, migrations, CRUD endpoints | 8–14 hours |
| 3. Job collection and filtering | First permitted source(s), manual URL/text import, filters, deduplication | 6–10 hours |
| 4. Explainable matching | Requirement extraction, rule-based score, match explanations | 8–12 hours |
| 5. AI cover-letter drafting | LLM service abstraction, grounded prompts, draft editing, tests | 10–16 hours |
| 6. Tracking and dashboard | Application lifecycle, notes, status updates, frontend | 10–18 hours |
| 7. Browser form preparation | Playwright prototype, supported fields, preview and human handoff | 12–20 hours |
| 8. Quality and release preparation | Tests, security review, documentation, demo data, CI | 10–16 hours |
| **Total** | **End-to-end first portfolio version** | **78–130 hours** |

### Suggested order

Build and test the foundation before browser automation. A reliable job database, candidate profile, matching explanation, and cover-letter workflow make a stronger and safer first version than an early automation script that fills websites unreliably.

A practical first portfolio release could include milestones 0–6. Treat browser form preparation as a separate advanced feature.

## 8. Definition of a good first release

The first portfolio-ready version should let a user:

- Configure job preferences and maintain a candidate profile.
- Add jobs manually and from at least one permitted source.
- Filter and save relevant opportunities.
- See an understandable match explanation.
- Generate and edit a truthful, tailored cover-letter draft.
- Track each application and its status.
- Run the project locally using documented setup instructions.
- Run automated tests.
- Demonstrate the application using synthetic data, without exposing personal documents or credentials.

Browser-assisted form preparation is not required for this first release.

## 9. Working agreement and next steps

1. Open the existing repository in the IDE.
2. Give the IDE assistant the prompt in Section 6.
3. Review its audit and compare it with this plan.
4. Approve one small milestone at a time.
5. Keep this document updated when architecture, scope, or estimates change.

**Important:** The estimates are approximate, not deadlines. Prioritize a working, understandable, secure application over implementing every planned feature at once.
