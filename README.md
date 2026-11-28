# EV SmartConnect

An AI-powered Electric Vehicle Management Web Application built with **React**, **Tailwind CSS**, **Chart.js**, **Leaflet / OpenStreetMap**, **FastAPI**, **SQLAlchemy**, **MySQL**, and **Scikit-learn**.

## Project Folder Structure

```text
ev-smartconnect-app/
├── backend/
│   ├── app/
│   │   ├── models/entities.py       # SQLAlchemy ORM models (9 tables)
│   │   ├── routes/                  # Modular REST routers (auth, vehicles, telemetry, predictions, charging, maintenance, trips, admin)
│   │   ├── schemas/schemas.py       # Pydantic v2 validation schemas
│   │   ├── utils/                   # Argon2 + JWT security and Haversine geo utilities
│   │   ├── config.py                # Environment-driven Pydantic settings
│   │   ├── database.py              # MySQL / SQLite SQLAlchemy engine
│   │   ├── dependencies.py          # JWT Bearer & RBAC guards
│   │   └── main.py                  # FastAPI entrypoint & middleware
│   ├── .env.example
│   └── requirements.txt
├── database/
│   ├── schema.sql                   # Complete MySQL 8.0 DDL schema
│   └── init_db.py                   # Table initialization & demo seeder
├── ml/
│   ├── artifacts/                   # Trained .joblib models, dataset CSV, metrics JSON
│   ├── train_models.py              # Random Forest Regressor + Isolation Forest training pipeline
│   ├── predictor.py                 # Inference & dual-layer anomaly detection engine
│   └── simulator.py                 # Realistic EV telemetry sensor simulator (API & CLI)
├── frontend/
│   ├── src/
│   │   ├── api/                     # Axios client + endpoint wrappers
│   │   ├── components/              # Sidebar layout, notification panel, protected routes, UI primitives
│   │   ├── context/                 # AuthContext & VehicleContext
│   │   ├── pages/                   # All 11 application pages
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env.example
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_vehicles_telemetry.py
│   ├── test_ml_and_predictions.py
│   └── test_charging_trips_admin.py
└── docs/
    └── API_DOCUMENTATION.md
```

## Installation & Setup

### 1. Backend & ML Environment

```bash
cd ev-smartconnect-app
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

pip install -r backend/requirements.txt
```

### 2. Configure Environment Variables

Copy `backend/.env.example` to `backend/.env` and update `SECRET_KEY` and `DATABASE_URL`:

```env
SECRET_KEY=<generate-long-random-secret>
DATABASE_URL=mysql+pymysql://<mysql_user>:<mysql_password>@localhost:3306/ev_smartconnect
```

Create the MySQL schema if using MySQL 8.0+:

```bash
mysql -u root -p < database/schema.sql
```

*(For local evaluation without MySQL credentials, the default `DATABASE_URL` in `.env.example` uses local SQLite `ev_smartconnect.db`.)*

### 3. Train AI/ML Models & Initialize Database

```bash
python ml/train_models.py
python database/init_db.py
```

### 4. Run Backend Server

```bash
python -m uvicorn backend.app.main:app --reload --port 8000
```

API Docs available at `http://127.0.0.1:8000/docs`.

### 5. Run Frontend App

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. You can click **Demo EV Driver** or **Demo Fleet Admin** on the login page to auto-bootstrap and populate demo accounts.

## EV Telemetry Simulator CLI

Export 150 simulated telemetry rows to CSV:

```bash
python ml/simulator.py --export-csv ml/artifacts/simulated_telemetry_sample.csv --samples 150
```

Stream live packets to a running backend:

```bash
python ml/simulator.py --stream --api-url http://127.0.0.1:8000 --token <JWT_TOKEN> --vehicle-id 1 --interval 2.0 --steps 20
```

## Running Automated Tests

```bash
pytest -v tests/
```

## Production Deployment

1. **Database**: Provision managed MySQL 8.0 (AWS RDS, Azure Database for MySQL, or PlanetScale) and apply `database/schema.sql`.
2. **Backend**: Build with `pip install -r backend/requirements.txt && python ml/train_models.py` and run with `uvicorn backend.app.main:app --host 0.0.0.0 --port $PORT`. Set `APP_ENV=production`, `DEBUG=false`, strong `SECRET_KEY`, `DATABASE_URL`, and production `CORS_ORIGINS`.
3. **Frontend**: Set `VITE_API_URL=https://<your-api-domain>/api`, run `npm run build`, and deploy `frontend/dist/` to Vercel, Netlify, or Nginx.
