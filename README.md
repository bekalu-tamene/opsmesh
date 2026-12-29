# OpsMesh — Human-Supervised AI Lead Operations

**OpsMesh is a human-in-the-loop AI workflow platform for B2B lead research, qualification, outreach drafting, and approval-controlled execution.** It turns inbound leads into reviewable opportunities while keeping consequential actions—especially email delivery—behind explicit human approval.

[![CI](https://github.com/bekalutamene160-byte/opsmesh/actions/workflows/ci.yml/badge.svg)](https://github.com/bekalutamene160-byte/opsmesh/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Why OpsMesh

Sales automation often combines enrichment, qualification, email drafting, and CRM updates. OpsMesh explores a safer pattern: AI specialists can perform bounded workflow steps, but the system pauses for people when evidence is insufficient and before outreach is sent.

The goal is not to remove human responsibility. It is to make lead operations more structured, observable, repeatable, and reviewable.

## Core capabilities

- **Lead intake:** manual entry, webhooks, named lead sources, website embed, Tally integration, and chat handoff.
- **Research and qualification:** provider-backed company/contact research followed by structured qualification.
- **Evidence-aware drafting:** generates an outreach draft and subjects it to critic/guardrail checks before approval.
- **Two human approval gates:** a review gate when research is insufficient or qualification needs review, and a mandatory approval gate before email sending.
- **Workflow orchestration:** a validated state machine, checkpoints, resume behavior, and a background worker.
- **CRM integration:** HubSpot adapter and recorded CRM outcomes; the hosted Render blueprint is configured for read-only CRM demo behavior.
- **Email delivery controls:** mock, Resend, and SMTP provider paths with a kill switch, test-recipient restrictions, delivery status, and webhook reconciliation.
- **Lead relationship memory:** stores relevant lead facts and engagement history to inform later workflow runs.
- **Forecasting:** explainable conversion estimates with a stored rationale rather than invented performance data.
- **Dashboard and observability:** leads, runs, approvals, activity, integrations, and operational status.
- **Deterministic evaluation:** scenario-based workflow tests that use mock providers and do not require live API keys.

## Workflow

Lead intake → research → evidence review when needed → qualification → outreach draft → critic and guardrails → human send approval → email provider → CRM update and activity record.

If research is insufficient or the qualification needs review, the workflow pauses for a human decision. A rejected draft or rejected approval does not proceed to sending. The workflow is governed by a 16-state state machine.

Approval records are bound to the approved payload and are single-use; the tool gateway applies policy checks around scope, approvals, idempotency, rate limits, and audit logging.

## Architecture and technology

| Layer | Implementation |
|---|---|
| API | Python, FastAPI, Uvicorn |
| Workflow | Supervisor, state machine, checkpoint/resume, background worker |
| AI | Groq integration with mock provider support |
| Research | Exa integration with mock provider support |
| Email | Resend and SMTP adapters, plus mock provider |
| CRM | HubSpot adapter, plus mock provider |
| Persistence | SQLite for local use; PostgreSQL support through SQLAlchemy and migrations |
| Interface | Static HTML, CSS, and JavaScript served by FastAPI |
| Validation | Pydantic schemas, policy gateway, guardrails, pytest, deterministic evaluation scenarios |
| Deployment | Docker and Render Blueprint |

Provider integrations are configurable. The local defaults use mock providers so the interface and workflow can be explored without external credentials.

## Run locally

### Requirements

- Python 3.11 or newer
- Git

### Install

    git clone https://github.com/bekalutamene160-byte/opsmesh.git
    cd opsmesh

    python -m venv .venv
    # Windows PowerShell:
    .venv\Scripts\Activate.ps1
    # macOS / Linux:
    # source .venv/bin/activate

    python -m pip install --upgrade pip
    pip install -r requirements.txt

### Configure and run

Create a local environment file by copying .env.example to .env. Then start the API:

    uvicorn opsmesh.api.app:create_app --factory --host 127.0.0.1 --port 8000 --reload

Open http://127.0.0.1:8000/. In the local default configuration, mock providers allow you to explore the workflow without live API keys. The default SQLite database is stored at ./data/opsmesh.db.

To use a separate worker process, configure the worker mode for that deployment and run:

    python -m opsmesh.worker

See .env.example and the in-app documentation for the complete configuration reference.

## Configuration and integrations

All application settings use the OPSMESH_ environment-variable prefix.

| Variable | Purpose |
|---|---|
| OPSMESH_LLM_PROVIDER / OPSMESH_LLM_API_KEY | Language-model provider and credential |
| OPSMESH_RESEARCH_PROVIDER / OPSMESH_EXA_API_KEY | Research provider and credential |
| OPSMESH_EMAIL_PROVIDER / OPSMESH_EMAIL_API_KEY | Email provider and credential |
| OPSMESH_CRM_PROVIDER / OPSMESH_CRM_API_KEY | CRM provider and credential |
| OPSMESH_DATABASE_URL | PostgreSQL connection string; when unset, local SQLite is used |
| OPSMESH_EMAIL_KILL_SWITCH | Blocks real email delivery when enabled |
| OPSMESH_EMAIL_TEST_RECIPIENT | Restricts demo/test sending to an explicitly approved recipient |
| OPSMESH_ACCESS_MODE | single_user_demo or the configured multi-user authentication mode |

Never commit .env files, provider credentials, webhook secrets, or session secrets.

## Demo and deployment behavior

The Render Blueprint in render.yaml creates an API service, a background worker, and a managed PostgreSQL database. Its current configuration is deliberately a **single-user demonstration deployment**:

- OPSMESH_ACCESS_MODE is set to single_user_demo.
- CRM demo mode is read_only.
- Email delivery is restricted by the configured test-recipient and sender settings.
- Provider credentials must be supplied through Render's secret environment variables.

Do not interpret the hosted demo configuration as an unrestricted customer deployment. The local SQLite file is durable across local process restarts, but a container's filesystem can be ephemeral. Use the managed PostgreSQL configuration (or another persistent database) when deploying to an environment where container replacement must not lose application data.

Real email sending depends on provider credentials, sender/domain verification, the kill switch, and recipient restrictions. A workflow status alone should not be taken as proof that an email reached an inbox; inspect the recorded delivery outcome and provider events.

## Tests and evaluation

The repository includes unit, API, integration, security, failure-injection, and scenario-evaluation tests. The scenario file currently contains 32 deterministic cases.

    # Unit/API/security tests
    python -m pytest tests/ -q --ignore=tests/integration

    # Inspect the deterministic evaluation runner options
    python -m opsmesh.eval.runner --help

The documented historical test audit is in docs/audit/BASELINE_TEST_RESULTS.md. It records a 739-test run from November 2026 and also describes what that run did not cover. No unverified current test-count badge is used here.

## Project structure

    opsmesh/
    ├── opsmesh/
    │   ├── api/             # FastAPI application and routes
    │   ├── adapters/        # Database, LLM, research, email and CRM providers
    │   ├── specialists/     # Research, qualification, drafting and critic roles
    │   ├── guardrails/      # Input/output validation and safety checks
    │   ├── eval/            # Scenario runner and deterministic mocks
    │   ├── supervisor.py    # Workflow orchestration and checkpoint/resume
    │   ├── state_machine.py # Validated workflow states and transitions
    │   ├── approval_gate.py # Human approval workflow
    │   ├── tool_gateway.py  # Policy enforcement and audit boundary
    │   └── worker.py        # Background processing
    ├── tests/               # Unit, API, integration, security and failure tests
    ├── alembic/             # Database migrations
    ├── docs/                # Audit, architecture and operational documentation
    ├── render.yaml          # Render deployment blueprint
    └── .env.example         # Environment template

## Current limitations

- The hosted blueprint is a single-user demo, not a validated multi-customer SaaS deployment.
- Live research, email, and CRM behavior depends on external provider credentials and account restrictions.
- The configured Render demo keeps CRM operations read-only and email sending constrained.
- The historical test audit explicitly identifies workflow-recovery and real-provider end-to-end coverage gaps; passing unit tests alone do not establish production readiness.
- Lead qualification, research summaries, and AI-written outreach require human review before business use.

## License

MIT. See LICENSE.

---

Built by **Bekalu Tamene**.
