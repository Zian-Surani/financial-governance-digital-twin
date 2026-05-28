# Financial Governance Digital Twin

AI-assisted enterprise governance platform for finding control-bypass pathways, policy gaps, suspicious vendor relationships, and audit evidence trails across simulated financial operations.

This repository was prepared as a **Hacksplosion 2026 final submission**. It packages the final demo build, documentation, sample policy assets, and the product screenshots needed to review the project publicly.

Project walkthrough: [Google Drive explanation video](https://drive.google.com/file/d/1t3OjD9jHyOnTqM62oqP1Mywr3hgOFbwX/view?usp=sharing)

## What it does

- Builds a financial digital twin from vendors, employees, invoices, approvals, payments, and relationship data.
- Detects governance bypass pathways with NetworkX graph analysis and deterministic rule reasoning.
- Scores suspicious cases with a local trust/risk engine and explains why each case was flagged.
- Supports admin, auditor, and risk analyst roles with JWT auth, RBAC, account lockout, and audit logs.
- Lets admins upload policy documents and regulatory signals, then convert obligations into company rules.
- Gives auditors an investigation workspace, graph explorer, report writer, signed evidence bundle export, and runtime telemetry.
- Runs in air-gapped deterministic mode by default, with optional redacted external AI analysis when an API key is configured.

## Screenshots

The full screenshot set is stored in [`images/`](./images/). The gallery below is intentionally embedded in the main README so the public repository shows the product visually without extra navigation.

| | |
|---|---|
| <img src="images/screenshot-01.png" width="420" alt="Product screenshot 01" /> | <img src="images/screenshot-02.png" width="420" alt="Product screenshot 02" /> |
| <img src="images/screenshot-03.png" width="420" alt="Product screenshot 03" /> | <img src="images/screenshot-04.png" width="420" alt="Product screenshot 04" /> |
| <img src="images/screenshot-05.png" width="420" alt="Product screenshot 05" /> | <img src="images/screenshot-06.png" width="420" alt="Product screenshot 06" /> |
| <img src="images/screenshot-07.png" width="420" alt="Product screenshot 07" /> | <img src="images/screenshot-08.png" width="420" alt="Product screenshot 08" /> |
| <img src="images/screenshot-09.png" width="420" alt="Product screenshot 09" /> | <img src="images/screenshot-10.png" width="420" alt="Product screenshot 10" /> |
| <img src="images/screenshot-11.png" width="420" alt="Product screenshot 11" /> | <img src="images/screenshot-12.png" width="420" alt="Product screenshot 12" /> |
| <img src="images/screenshot-13.png" width="420" alt="Product screenshot 13" /> | <img src="images/screenshot-14.png" width="420" alt="Product screenshot 14" /> |
| <img src="images/screenshot-15.png" width="420" alt="Product screenshot 15" /> | <img src="images/screenshot-16.png" width="420" alt="Product screenshot 16" /> |
| <img src="images/screenshot-17.png" width="420" alt="Product screenshot 17" /> | <img src="images/screenshot-18.png" width="420" alt="Product screenshot 18" /> |
| <img src="images/screenshot-19.png" width="420" alt="Product screenshot 19" /> | <img src="images/screenshot-20.png" width="420" alt="Product screenshot 20" /> |
| <img src="images/screenshot-21.png" width="420" alt="Product screenshot 21" /> | <img src="images/screenshot-22.png" width="420" alt="Product screenshot 22" /> |
| <img src="images/screenshot-23.png" width="420" alt="Product screenshot 23" /> | <img src="images/screenshot-24.png" width="420" alt="Product screenshot 24" /> |

## Architecture

```text
frontend/ Next.js control room
    |
    | REST API
    v
backend/ FastAPI service
    |
    +-- app/api/            Auth, graph, rules, governance, investigation, regintel
    +-- app/core/           Decision engine, policy parsing, trust scoring, AI governance
    +-- app/graph/          NetworkX graph builder and graph payload export
    +-- app/security/       JWT, RBAC, audit chain, API guard, encryption
    +-- app/observability/  Metrics, events, runtime health
    +-- app/data/           Simulated enterprise dataset only; runtime DB is ignored
```

The backend keeps deterministic local reasoning as the source of truth. Optional external AI calls are used only for supplemental agent opinions after the payload is redacted by the model governor.

## AI automation

The project uses AI in two places:

1. **Runtime AI automation in the app**
   - `SecureAIInferenceEngine` performs deterministic local risk banding, explanations, and rule scoring.
   - `MultiAgentOrchestrator` creates graph analyst, policy critic, counterfactual, and remediation agent opinions.
   - `ModelGovernor` allows only configured models and redacts entity IDs, case IDs, and high-value numbers before any external egress.
   - `ComplianceEngine` can enrich uploaded government/policy text into compliance obligations when external AI is enabled.

2. **Build and documentation workflow**
   - AI assistance was used to structure the hackathon solution, connect backend and frontend flows, write documentation, and harden the public repo.
   - The implementation remains auditable: deterministic rules, explicit endpoints, tests, security scans, and folder-level README files explain what each module does.

More detail is in [`docs/AI_AUTOMATION.md`](./docs/AI_AUTOMATION.md).

## Repository structure

| Path | Purpose |
|---|---|
| [`.github/`](./.github/) | GitHub Actions quality/security workflow documentation. |
| [`backend/`](./backend/) | FastAPI backend, security controls, tests, persistence, graph/rule engines, and API routes. |
| [`docs/`](./docs/) | Public documentation for setup, structure, architecture, and AI automation. |
| [`frontend/`](./frontend/) | Next.js 16 dashboard, landing experience, graph UI, investigation workspace, and report tools. |
| [`images/`](./images/) | Screenshot gallery embedded above. |
| [`sample-policy-pdfs/`](./sample-policy-pdfs/) | Tiny generated policy PDFs used to demonstrate document ingestion. |
| [`tools/`](./tools/) | Helper scripts for generating sample assets. |
| [`requirements.txt`](./requirements.txt) | Backend runtime dependency bootstrap. |
| [`CHANGELOG.md`](./CHANGELOG.md) | Summary of the final build changes. |

Every project-owned folder has a README or is covered by the structure guide in [`docs/PROJECT_STRUCTURE.md`](./docs/PROJECT_STRUCTURE.md).

## Quick start

### 1. Backend

```powershell
cd decision-digital-twin
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
Copy-Item .env.example .env
cd backend
uvicorn app.main:app --reload --env-file ..\.env
```

Backend docs open at `http://127.0.0.1:8000/docs`.

### 2. Frontend

```powershell
cd decision-digital-twin\frontend
npm install
npm run dev
```

Frontend opens at `http://localhost:3000`.

Default demo users from `.env.example`:

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `Admin@12345` |
| Auditor | `auditor` | `Auditor@12345` |
| Risk analyst | `risk_analyst` | `Risk@12345` |

See [`docs/SETUP.md`](./docs/SETUP.md) for the full local runbook.

## Demo flow

1. Sign in as `admin`.
2. Load the bundled simulated dataset from the dashboard or `GET /dataset/load`.
3. Run rule evaluation and pathway detection.
4. Review the graph, suspicious cases, policy controls, and runtime telemetry.
5. Upload a sample policy PDF from `sample-policy-pdfs/`.
6. Open an investigation, review agent analysis, write a report, and export a signed evidence bundle.
7. Sign in as `auditor` to verify restricted case visibility and auditor-focused tooling.

## Key API areas

- Auth and users: `/auth/login`, `/auth/users`
- Dataset and graph: `/dataset/load`, `/ingest`, `/graph`
- Rules and pathways: `/rules/run`, `/rules/simulate`, `/pathways`
- Investigation and evidence: `/investigation/{case_id}`, `/investigation/{case_id}/agents`, `/investigation/{case_id}/bundle`
- Governance: `/governance/policies`, `/governance/policies/{company_id}/rules/upload`, `/governance/assignments`, `/governance/alerts/{company_id}`
- Regulatory intelligence: `/regintel/signals`, `/regintel/signals/upload`
- Monitoring: `/system/state`, `/system/metrics`, `/system/audit/verify`, `/system/backup`

## Quality and security

- Backend tests: `cd backend; python -m pytest -q`
- Frontend lint/build: `cd frontend; npm run lint; npm run build`
- Security gate: `cd backend; powershell -File scripts\security_quality_gate.ps1`
- CI workflow: [`.github/workflows/security-quality.yml`](./.github/workflows/security-quality.yml)

Ignored files include real `.env` files, virtual environments, `node_modules`, build artifacts, runtime SQLite/audit data, backups, editor metadata, and local TypeScript error dumps.

## Notes

This is a hackathon-grade final submission and demo system, not a production banking platform. Use fresh secrets before any deployed environment and review the documented dependency exceptions in [`backend/SECURITY_EXCEPTIONS.md`](./backend/SECURITY_EXCEPTIONS.md).
