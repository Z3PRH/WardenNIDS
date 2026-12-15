# WardenNIDS

WardenNIDS is a full-stack network intrusion detection system for monitoring traffic, identifying known attacks and possible zero-day anomalies, and managing alert responses. It combines a React dashboard with a Django REST API and scikit-learn models, backed by PostgreSQL.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, React Router, TanStack Query, Axios, Tailwind CSS, Recharts
- **Backend:** Python, Django 6, Django REST Framework, Simple JWT
- **Machine Learning:** scikit-learn, pandas, NumPy, Joblib
- **Database:** PostgreSQL
- **ML Models:** Random Forest for known signatures and Isolation Forest for anomaly/zero-day detection

## Key Features

- Role-based access for **Admin**, **Primary Analyst**, and **Secondary Analyst**
- Live traffic and anomaly-score monitoring
- Alert, severity, quarantine, block-IP, and false-positive workflows
- CSV network-log audit with safety grading and recommendations
- Upload-based training for CIC-IDS, UNSW-NB15, NSL-KDD, and custom schemas
- Automatic dataset schema detection and model metric registration
- Synthetic traffic and alert generation for development and demonstrations
- Admin tools for users, model records, role approvals, and system history

## Project Structure

```text
Network_Traffic/
├── backend/
│   ├── backend/             # Django project settings and URLs
│   ├── traffic_monitor/     # Models, API views, ML engine, migrations
│   │   ├── artifacts/       # Saved model and preprocessing artifacts
│   │   └── management/commands/generate_traffic.py
│   └── requirement.txt
└── frontend/
    └── src/                 # React pages, components, and API client
```

## Prerequisites

- Python 3.12
- Node.js and npm
- PostgreSQL
- A database named `ml_model` (the default configuration can be changed in `backend/backend/settings.py`)

## Setup

### 1. Configure PostgreSQL

In `backend/backend/settings.py`, set `DATABASES` credentials for your local PostgreSQL server.

Example database configuration:

```text
ENGINE: django.db.backends.postgresql
NAME: ml_model
HOST: localhost
PORT: 5432
```

Create the database before running migrations.

### 2. Start the backend

From the repository root:

```powershell
cd backend
.venv\Scripts\activate
pip install -r requirement.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API will run at `http://127.0.0.1:8000`.

### 3. Start the frontend

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the Vite URL printed in the terminal, normally `http://localhost:5173`.

## Optional: Generate Live Demo Traffic

The simulator creates synthetic flows and alerts in PostgreSQL:

```powershell
cd backend
.venv\Scripts\activate
python manage.py generate_traffic
```

Useful options:

```powershell
python manage.py generate_traffic --limit 100
python manage.py generate_traffic --interval 0.5
python manage.py generate_traffic --burst
```

Stop continuous generation with `Ctrl+C`.

## Main API Areas

- `/api/token/` and `/api/token/refresh/` — JWT authentication
- `/api/register/` — account registration
- `/api/traffic/` and `/api/traffic/live/` — network traffic records and live feed
- `/api/traffic/stats/` — dashboard and threat statistics
- `/api/alerts/` — alert management
- `/api/model/train/` — dynamic model training
- `/api/audit-personal-log/` — personal CSV log audit
- `/api/upgrade-role/` and `/api/admin/*` — role and administration workflows

## Development

```powershell
# Backend checks and tests
cd backend
.venv\Scripts\activate
python manage.py check
python manage.py test

# Frontend build and lint
cd frontend
npm run build
npm run lint
```

## Configuration Notes
- The frontend API base URL is `http://127.0.0.1:8000/api` in `frontend/src/lib/api.ts`.
- CORS is currently open for development.
- Pretrained artifacts are stored in `backend/traffic_monitor/artifacts/`.
- Development settings contain plaintext-password handling and hard-coded database credentials; please replace these with environment variables and secure authentication before deployment.
