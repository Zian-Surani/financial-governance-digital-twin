# Project Structure

This map documents the project-owned folders that are part of the public repository.

| Path | Documentation | Purpose |
|---|---|---|
| `.github/` | [`.github/NOTES.md`](../.github/NOTES.md) | GitHub Actions and repository automation. |
| `.github/workflows/` | [`.github/workflows/WORKFLOWS.md`](../.github/workflows/WORKFLOWS.md) | CI workflow notes. |
| `backend/` | [`backend/README.md`](../backend/README.md) | FastAPI backend workspace. |
| `backend/app/` | [`backend/app/README.md`](../backend/app/README.md) | Application source root. |
| `backend/app/api/` | [`backend/app/api/README.md`](../backend/app/api/README.md) | API routers for auth, dataset, rules, graph, governance, investigation, reports, and regintel. |
| `backend/app/core/` | [`backend/app/core/README.md`](../backend/app/core/README.md) | Business logic: rules, pathway detection, AI governance, trust scoring, policy parsing, persistence helpers. |
| `backend/app/data/` | [`backend/app/data/README.md`](../backend/app/data/README.md) | Bundled simulated enterprise dataset. Runtime DB and audit logs are ignored. |
| `backend/app/graph/` | [`backend/app/graph/README.md`](../backend/app/graph/README.md) | NetworkX graph construction, export, and payload helpers. |
| `backend/app/models/` | [`backend/app/models/README.md`](../backend/app/models/README.md) | Pydantic models for enterprise entities, policies, cases, evidence, and API payloads. |
| `backend/app/observability/` | [`backend/app/observability/README.md`](../backend/app/observability/README.md) | Metrics, event tracking, and system status snapshots. |
| `backend/app/security/` | [`backend/app/security/README.md`](../backend/app/security/README.md) | Auth, RBAC, encryption, request guard, and audit chain code. |
| `backend/scripts/` | [`backend/scripts/README.md`](../backend/scripts/README.md) | Security and quality automation scripts. |
| `backend/tests/` | [`backend/tests/README.md`](../backend/tests/README.md) | Backend unit and integration tests. |
| `docs/` | [`docs/README.md`](./README.md) | Public documentation. |
| `frontend/` | [`frontend/README.md`](../frontend/README.md) | Next.js dashboard and landing application. |
| `frontend/src/app/` | Covered here | App Router pages, layouts, loading, and error surfaces. |
| `frontend/src/components/` | Covered here | Reusable UI components for landing, dashboard, graph, auth, and shared app shell. |
| `frontend/src/hooks/` | Covered here | Client-side React hooks. |
| `frontend/src/lib/` | Covered here | API client, backend types, and UI helpers. |
| `frontend/src/store/` | Covered here | Zustand dashboard state orchestration. |
| `frontend/public/` | Covered here | Static frontend assets from the Next.js scaffold. |
| `images/` | [`images/README.md`](../images/README.md) | Public screenshot gallery embedded in the main README. |
| `sample-policy-pdfs/` | [`sample-policy-pdfs/README.md`](../sample-policy-pdfs/README.md) | Generated sample policy documents for upload demos. |
| `tools/` | [`tools/README.md`](../tools/README.md) | Helper tooling for sample assets. |

Generated folders such as `.venv/`, `.venv312/`, `frontend/node_modules/`, `frontend/.next/`, runtime SQLite databases, audit logs, and backups are intentionally excluded.
