# Local Setup

These steps assume Windows PowerShell from the repository root.

## Backend

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
Copy-Item .env.example .env
cd backend
uvicorn app.main:app --reload --env-file ..\.env
```

Open `http://127.0.0.1:8000/docs`.

## Frontend

Use a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000`.

## Demo credentials

The default users are defined by `BOOTSTRAP_USERS_JSON` in `.env.example`.

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `Admin@12345` |
| Auditor | `auditor` | `Auditor@12345` |
| Risk analyst | `risk_analyst` | `Risk@12345` |

## Optional external AI mode

The app runs without external AI by default. To enable supplemental external analysis, set:

```env
ENABLE_EXTERNAL_AI=auto
OPENAI_API_KEY=your_key_here
EXTERNAL_AI_MODELS=gpt-4o-mini,gpt-4.1-mini
```

Runtime reasoning still keeps deterministic local rules as the source of truth.

## Validation

```powershell
cd backend
python -m pytest -q
```

```powershell
cd frontend
npm run lint
npm run build
```

```powershell
cd backend
powershell -File scripts\security_quality_gate.ps1
```
