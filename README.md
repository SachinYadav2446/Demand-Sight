<div align="center">

# 🚖 DemandSight: NYC Taxi Demand Forecasting System

**An AI-powered, real-time mobility intelligence platform forecasting ride demand across all 263 NYC TLC taxi zones.**

[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-19.2+-61DAFB.svg?style=flat&logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-8.0+-646C9A.svg?style=flat&logo=vite&logoColor=white)](https://vitejs.dev)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB.svg?style=flat&logo=python&logoColor=white)](https://www.python.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon_Serverless-4169E1.svg?style=flat&logo=postgresql&logoColor=white)](https://neon.tech)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg?style=flat&logo=docker&logoColor=white)](https://www.docker.com)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4-38B2AC.svg?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Live App](https://img.shields.io/badge/Live_App-Vercel-000000.svg?style=flat&logo=vercel&logoColor=white)](https://taxi-demand-forecasting-system-five.vercel.app/)
[![API Status](https://img.shields.io/badge/API-Render-46E3B7.svg?style=flat&logo=render&logoColor=black)](https://taxi-demand-forecasting-system-3u2p.onrender.com/health)

[🚀 Live Demo](https://taxi-demand-forecasting-system-five.vercel.app/) • [📡 API Docs](https://taxi-demand-forecasting-system-3u2p.onrender.com/docs) • [Architecture](#system-architecture) • [Features](#key-features) • [Quick Start](#getting-started) • [Deployment](#-live-deployment--hosting)

</div>

---

## 📌 Overview

**DemandSight** is an enterprise-grade demand prediction and fleet dispatch platform engineered for NYC Yellow Taxi operators, fleet dispatchers, and mobility planners. 

By combining statistical time-series modeling (**SARIMAX**, **Holt-Winters**) and machine learning (**LightGBM**, **Meta Prophet**, **Ensemble**) with real-time exogenous data feeds (**weather**, **concert/sports events**, **transit alerts**, and **flight volumes**), DemandSight accurately forecasts ride demand up to 72 hours in advance across all **263 official NYC Taxi & Limousine Commission (TLC) zones**.

---

## 🏛️ System Architecture

### High-Level Architecture (HLD)
The platform follows a decoupled, microservices-friendly architecture with serverless persistence and cloud edge delivery:

<div align="center">
  <img src="assets/HLD_Styled_White.png" alt="High Level Design Diagram" width="850px" />
</div>

### Low-Level Architecture (LLD)
Deep-dive into component interactions, inference pipelines, and background collectors:

<div align="center">
  <img src="assets/lld_diagram.png" alt="Low Level Design Diagram" width="850px" />
</div>

### User Journey & Consumer Flow
Operational workflow for drivers, dispatchers, and system administrators:

<div align="center">
  <img src="assets/consumerFLow.png" alt="Consumer Flow" width="850px" />
</div>

---

## ✨ Key Features

### 🗺️ Real-Time Intelligence GIS & Zone Mapping
- **263 TLC Zone Coverage**: Full interactive GeoJSON boundary visualization for Manhattan, Brooklyn, Queens, Bronx, and Staten Island.
- **Heatmaps & Treemaps**: Dynamic demand intensity overlays, wait-time heatmaps, and borough-level volume distribution.
- **Airport Hub Tracking**: Dedicated surge tracking for JFK Airport (Zone 132) and LaGuardia Airport (Zone 138).

### 🤖 Multi-Model Machine Learning Engine
- **SARIMAX Time-Series**: Seasonality-aware `(2,1,2) × (1,1,1,24)` modeling tuned on 2.7M+ real TLC trips.
- **Ensemble Forecaster**: Dynamic weighted fusion blending LightGBM gradient boosting, Holt-Winters exponential smoothing, and Prophet holiday regressors.
- **Model Lab Dashboard**: Side-by-side benchmark comparison (MAE, RMSE, $R^2$, MAPE, Training Latency) allowing operators to inspect and validate predictions.

### 🌐 Live Exogenous Signals
- **OpenWeatherMap Integration**: Live precipitation, temperature, and storm alerts adjusting demand multipliers.
- **Ticketmaster API**: Live tracking of stadium matches, concerts, and Broadway shows to predict pre/post-event spikes.
- **AviationStack**: Flight arrival delays and passenger volume fluctuations feeding airport zone models.
- **MTA Transit Feed**: Subway service disruptions that divert passenger traffic onto taxi networks.

### ⚡ Smart Dispatch & Fleet Allocation
- **Proactive Rebalancing**: Actionable recommendations directing idle vehicles from surplus areas to anticipated shortage zones.
- **Surge Probability Index**: Real-time surge scores assisting operators in dynamic pricing strategies.

### 🔐 Security & User Experience
- **Role-Based Access Control**: Differentiated dashboards for fleet **Operators** and **Drivers**.
- **Security**: JWT stateless authentication with `bcrypt` password hashing.
- **Interactive Walkthrough**: Built-in 6-step guided platform onboarding tour with dark/light theme switching.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, Framer Motion, Leaflet, React-Leaflet, Recharts, Lucide Icons, Axios |
| **Backend API** | FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2.0, Python-Jose (JWT), Passlib (Bcrypt) |
| **Machine Learning** | Statsmodels, LightGBM, Meta Prophet, Scikit-learn, Optuna, SciPy, Pandas, NumPy, PyArrow |
| **Database** | Neon Serverless PostgreSQL (Production) / SQLite with WAL mode (Local Fallback) |
| **DevOps & Cloud** | Docker, Docker Compose, Render (API Service), Vercel / Netlify (SPA Frontend) |

---

## 📁 Repository Structure

```text
├── assets/                  # Architecture diagrams & schematics (HLD, LLD, Flow)
├── backend/                 # FastAPI backend application
│   ├── core/                # Core configuration & settings
│   ├── model_service/       # ML models (SARIMAX, Prophet, LightGBM, Ensemble)
│   ├── routers/             # API routes (auth, forecasts, zones, intelligence)
│   ├── services/            # External API collectors (Weather, Events, Flights)
│   ├── database.py          # SQLAlchemy engine & Neon connection pooling
│   ├── Dockerfile           # Backend container definition
│   ├── main.py              # Application entrypoint & middleware
│   └── requirements.txt     # Python backend dependencies
├── frontend/                # React + Vite Single Page Application
│   ├── public/              # Static assets & Netlify _redirects
│   ├── src/
│   │   ├── components/      # UI components (ZoneMap, SmartDispatch, Tour, etc.)
│   │   ├── context/         # React Context providers (Theme, etc.)
│   │   ├── hooks/           # Custom React hooks (useAuth, etc.)
│   │   ├── lib/             # Axios API client
│   │   └── pages/           # Application views (Dashboard, Forecast, Model Lab)
│   ├── package.json         # Frontend dependencies & scripts
│   ├── vercel.json          # Vercel SPA rewrite configuration
│   └── vite.config.js       # Vite build configuration
├── scripts/                 # Utility & database migration scripts
├── docker-compose.yml       # Multi-container orchestration (DB + API)
├── Dockerfile               # Root Docker buildfile
└── README.md                # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
- [Docker](https://www.docker.com/) & Docker Compose
*or*
- [Python 3.12+](https://www.python.org/) and [Node.js 18+](https://nodejs.org/)

---

### Option A: Running with Docker Compose (Recommended)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/SachinYadav2446/Taxi-Demand-Forecasting-System-.git
   cd Taxi-Demand-Forecasting-System-
   ```

2. **Configure environment:**
   Create `backend/.env`:
   ```env
   DATABASE_URL=postgresql://myuser:mypassword@db:5432/taxidemand
   SECRET_KEY=change-this-in-production-use-a-strong-secret
   ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=60
   ```

3. **Start the containers:**
   ```bash
   docker compose up --build
   ```
   - Backend API: `http://localhost:8000`
   - Interactive Swagger Docs: `http://localhost:8000/docs`

---

### Option B: Local Manual Setup

#### 1. Backend Setup
```bash
cd backend
python -m venv .venv

# Windows:
.venv\Scripts\activate
# Linux/macOS:
# source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env

# Run FastAPI with live reload
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

#### 2. Frontend Setup
```bash
cd ../frontend
npm install
cp .env.example .env

# Start Vite dev server
npm run dev
```
Open `http://localhost:5173` in your browser.

---

## 🔑 Environment Variables Reference

### Backend (`backend/.env`)
| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `DATABASE_URL` | PostgreSQL or Neon DB connection string | `postgresql://user:pass@host/db?sslmode=require` |
| `SECRET_KEY` | Secret key for JWT signing | `your-secret-key-min-32-chars` |
| `ALGORITHM` | JWT hashing algorithm | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime | `30` |
| `OPENWEATHER_API_KEY` | *(Optional)* OpenWeatherMap API Key | Free tier key |
| `TICKETMASTER_API_KEY`| *(Optional)* Ticketmaster Events API Key | Free tier key |
| `AVIATIONSTACK_API_KEY`| *(Optional)* AviationStack Flights API Key| Free tier key |

### Frontend (`frontend/.env`)
| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `VITE_API_URL` | Base URL of the deployed or local backend API | `http://localhost:8000` |

---

## 📡 API Reference

Interactive API documentation with Swagger UI is available at `/docs` on the backend server.

### Authentication
- `POST /auth/register` — Create new operator or driver account.
- `POST /auth/login` — Authenticate and receive JWT bearer token.
- `GET /auth/me` — Fetch current authenticated user profile.

### Taxi Zones & Intelligence
- `GET /zones/` — Retrieve list of all 263 TLC zones with boroughs and metadata.
- `GET /zones/{zone_id}` — Zone detail, baseline statistics, and recent volumes.
- `GET /zones/geojson` — Full GeoJSON polygon dataset for map rendering.

### Demand Forecasting
- `GET /forecasts/zone/{zone_id}` — Generate hourly/daily SARIMAX forecast for a zone.
- `GET /forecasts/surge-zones` — High-demand surge zones ranking.
- `POST /enhanced-forecasts/predict` — Multi-signal forecast enriched with live weather & events.
- `GET /enhanced-forecasts/compare` — Compare model performance (SARIMAX vs LightGBM vs Prophet vs Ensemble).
- `GET /enhanced-forecasts/feature-importance` — Global feature attribution scores.

### Health
- `GET /health` — Verifies database connection and API service readiness.

---

## 🌐 Live Deployment & Hosting

| Service | Platform | Live URL |
| :--- | :--- | :--- |
| **Frontend (React + Vite SPA)** | Vercel | [taxi-demand-forecasting-system-five.vercel.app](https://taxi-demand-forecasting-system-five.vercel.app/) |
| **Backend API (FastAPI + Docker)** | Render | [taxi-demand-forecasting-system-3u2p.onrender.com](https://taxi-demand-forecasting-system-3u2p.onrender.com) |
| **Interactive API Docs (Swagger)** | Render | [/docs](https://taxi-demand-forecasting-system-3u2p.onrender.com/docs) |
| **Health Check** | Render | [/health](https://taxi-demand-forecasting-system-3u2p.onrender.com/health) |
| **Database** | Neon Serverless PostgreSQL | Pooled PostgreSQL (`2.7M+` rows) |

> **Note:** The Render free tier spins down after 15 minutes of inactivity, so the first API request after idle time may take ~50 seconds to wake up.

### Deploy Backend to **Render**
1. Connect repository `SachinYadav2446/Taxi-Demand-Forecasting-System-` to [Render](https://render.com).
2. Create a new **Web Service**:
   - **Environment**: `Docker`
   - **Branch**: `main`
   - **Dockerfile Path**: `backend/Dockerfile`
   - **Docker Context**: `.` (Root)
3. Add Environment Variables:
   - `DATABASE_URL`: Your Neon PostgreSQL connection string.
   - `SECRET_KEY`: Secure secret string.

### Deploy Frontend to **Vercel**
1. Import repository into [Vercel](https://vercel.com).
2. Configure settings:
   - **Root Directory**: `frontend`
   - **Framework Preset**: `Vite`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
3. Add Environment Variable:
   - `VITE_API_URL`: Your deployed Render backend URL.
4. Deploy! SPA rewrites are pre-configured in `frontend/vercel.json`.

---

## 📄 License & Attribution

- **Dataset**: [NYC Taxi & Limousine Commission (TLC) Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).
- **License**: MIT License. See [LICENSE](LICENSE) for details.

Developed with ❤️ by [Sachin Yadav](https://github.com/SachinYadav2446).
