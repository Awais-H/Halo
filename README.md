# Halo Monorepo

[Project Demo Video](https://youtu.be/y_XIrJ0hZVw)

Healthcare communication and monitoring monorepo with:
- an integrated hospital app (`frontend/Healthcare-Frontend`) using Next.js + Three.js
- a FastAPI backend (`Backend/GenAI-Genesis-2026`) for doctor/patient/call workflows

## What actually runs for each command

Run these two processes:

1) Backend API

```bash
cd Backend/GenAI-Genesis-2026
uvicorn main:app --host 0.0.0.0 --port 8000
```

2) Integrated frontend (Nurse + Doctor modes, Three.js scene)

```bash
cd frontend/Healthcare-Frontend
npm install
npm run dev
```

This is the primary product path.

If backend runs on `:8000`, set:

```bash
DOCTOR_API_BASE_URL=http://127.0.0.1:8000
```

before starting `frontend/Healthcare-Frontend` so Doctor mode points to the correct API.

## Runtime map

| Path | Runtime | Role | Status |
|---|---|---|---|
| `Backend/GenAI-Genesis-2026` | FastAPI | API, Twilio webhook orchestration, patient/session data | Active |
| `frontend/Healthcare-Frontend` | Next.js + Three.js (`@react-three/fiber`, `@react-three/drei`) | Integrated nurse/doctor web app | Active |

## Structure cleanup applied

Removed redundant and legacy subtrees:
- `frontend/Healthcare-Frontend/Backend/GenAI-Genesis-2026`
- `frontend/Healthcare-Frontend/analysis_service`
- `visualization`
- legacy frontend files under `frontend/` (except `frontend/Healthcare-Frontend`)
- legacy Flask stack files at repo root (`app.py`, `ai_service.py`, `tts_service.py`, `db.py`, `database.json`, `audio/`, `twilio-test.py`)

Deployment helpers now point to the real backend path:
- `deploy_backend_elevenlabs.py` -> `Backend/GenAI-Genesis-2026`
- `add_elevenlabs_to_deploy.py` -> `Backend/GenAI-Genesis-2026/.env`

## Professional project layout (current)

```text
.
├── Backend/
│   └── GenAI-Genesis-2026/        # Active FastAPI backend
├── frontend/
│   └── Healthcare-Frontend/       # Active integrated Next.js + Three.js app
└── README.md
```

## Recommended development workflow

Treat only these as source-of-truth:
- `Backend/GenAI-Genesis-2026`
- `frontend/Healthcare-Frontend`
