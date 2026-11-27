# MediFusion-AQ: Complete System Setup & Deployment Guide

Welcome to **MediFusion-AQ** (*An Explainable, Multimodal and Uncertainty-Aware Adaptive Multi-Disease Prediction and Clinical Decision-Support System*).

This guide provides step-by-step instructions to configure, run, and test both the **FastAPI Backend** and the **Flutter Mobile Application** on your local machine.

---

## 1. System Requirements & Prerequisites

Ensure the following runtimes are installed on your host system:

| Component | Minimum Version | Verified Version | Notes |
|---|---|---|---|
| **Python** | 3.10.x | 3.10.11 | Python 3.11/3.12 also supported |
| **Flutter SDK** | 3.16.x | 3.24.x | Channel stable |
| **Dart SDK** | 3.2.x | 3.5.x | Bundled with Flutter |
| **Git** | 2.30+ | Any modern | For version control |
| **Node.js** | 18.x (Optional) | Any LTS | If running web preview tools |

---

## 2. Repository Layout

```
final project/
├── backend/
│   ├── app/
│   │   ├── api/          # FastAPI REST routers (endpoints.py)
│   │   ├── core/         # Settings, safety guards, security
│   │   ├── db/           # SQLAlchemy 2.0 models and session management
│   │   ├── providers/    # Healthcare discovery (OSM & Google Places New)
│   │   ├── schemas/      # Pydantic v2 request/response contracts
│   │   └── services/     # Prediction, uncertainty, adaptive questioning, NLP
│   └── main.py           # Application entrypoint
├── mobile/
│   ├── lib/              # Flutter Dart application code
│   │   ├── models/       # Client-side data models
│   │   ├── providers/    # State management (ChangeNotifier / Provider)
│   │   ├── screens/      # UI screens (triage, nearby care, results)
│   │   └── services/     # API client and device services (GPS, audio)
│   └── test/             # Flutter widget and unit tests
├── ml/
│   ├── artifacts/        # Serialized models (.joblib, .pt, confusion graph)
│   └── train.py          # Reproducible model training pipeline
├── data/
│   ├── knowledge/        # Clinical ontologies, red flags, specialty mappings
│   └── raw/              # Benchmark clinical dataset
├── docs/                 # Architectural specifications, audits, model cards
├── tests/                # Pytest backend test suite (158+ tests)
├── .env.example          # Environment variable template
├── requirements.txt      # Python dependencies
└── SETUP.md              # This setup document
```

---

## 3. Backend Setup & Local Launch

### Step 3.1: Python Environment Setup
Open a terminal in the project root:

```bash
# Windows PowerShell:
python -m venv venv
.\venv\Scripts\Activate.ps1

# Linux / macOS:
python3 -m venv venv
source venv/bin/activate
```

### Step 3.2: Install Python Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Step 3.3: Configure Environment Variables
Copy the template configuration:
```bash
# Windows PowerShell:
Copy-Item .env.example .env

# Linux / macOS:
cp .env.example .env
```

Edit `.env` to configure your environment:
- For zero-credential setup: Keep `PLACES_PROVIDER=osm` (OpenStreetMap Overpass API, keyless and free).
- For Google Places: Set `PLACES_PROVIDER=google` and provide `GOOGLE_MAPS_API_KEY=your_key_here`.

### Step 3.4: Launch FastAPI Development Server
```bash
python -m uvicorn backend.app.main:app --host 0.0.0.0 --port 8000 --reload
```
The API is now running at `http://localhost:8000`.
- Interactive Swagger documentation: `http://localhost:8000/docs`
- ReDoc interface: `http://localhost:8000/redoc`

### Optional: Local synthetic hospital demo
For local development only, start the backend in research mode and explicitly enable the test facility. Set a private password of at least 12 characters:

```powershell
$env:APP_ENV = "research"
$env:ENABLE_LOCAL_DEMO_HOSPITAL = "true"
$env:MEDIFUSION_DEMO_HOSPITAL_PASSWORD = "choose-a-private-password"
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --reload
```

In the app, select **Hospital staff** and sign in with:

- Email: `demo-hospital@medifusion.local`
- Password: the value set in `MEDIFUSION_DEMO_HOSPITAL_PASSWORD`

Hospital sign-in no longer asks for a facility code. Hospital self-registration creates a facility account that remains pending until the facility is verified; it cannot access the hospital dashboard before verification. The local demo facility is clearly labeled **TEST ONLY**, is available in local facility results even when the current test location is outside Chennai (its displayed distance is calculated from demo coordinates in Chennai), and is automatically disabled unless the backend runs in research mode with the explicit enable flag. Use synthetic patient accounts and test information only; do not send real patient information to this demo facility. For a deployed/shared app or real patient requests, use an authorized, verified healthcare facility instead.

### Step 3.5: Run Backend Automated Tests
MediFusion-AQ has an exhaustive test suite covering all prediction, triage, uncertainty, and healthcare discovery layers:
```bash
python -m pytest tests/ -v
```
All 158 tests should pass with 100% success rate.

---

## 4. Mobile Application Setup (Flutter)

### Step 4.1: Switch to Mobile Directory & Fetch Packages
```bash
cd mobile
flutter pub get
```

### Step 4.2: Run Flutter Tests
Ensure all mobile widgets and state providers pass their unit and widget tests:
```bash
flutter test
```
All 35 tests should pass cleanly.

### Step 4.3: Launch Mobile Application
Ensure you have an emulator running or a physical device connected:
```bash
# To view available devices:
flutter devices

# Run on your default device:
flutter run

# Or run targeting Chrome for rapid UI testing:
flutter run -d chrome
```

---

## 5. System Health Verification

Once the backend is running, verify system health via your browser or curl:

### 1. General System Health
```bash
curl http://localhost:8000/api/v1/health
```
Response:
```json
{
  "status": "healthy",
  "app_mode": "production",
  "models_loaded": true,
  "database_connected": true
}
```

### 2. Healthcare Provider Diagnostics
```bash
curl http://localhost:8000/api/v1/care/provider-health
```
Response:
```json
{
  "active_provider": "osm",
  "configured": true,
  "google_places_configured": false,
  "osm_configured": true,
  "anti_fake_rule_active": true
}
```

---

## 6. Important Safety & Architectural Rules

1. **Absolute Anti-Fake Rule**:
   In `APP_ENV=production`, mock doctors (`Dr. Rajesh Sundaram`, etc.) or fabricated appointment slots are strictly prohibited. The system will intentionally fail-closed and return typed errors rather than inventing fictitious medical facilities.
2. **Keyless Default**:
   MediFusion-AQ is pre-configured to use OpenStreetMap Overpass API out-of-the-box so you can run the system and discover live nearby hospitals and clinics without entering any paid API keys.
3. **Multi-State Evidence**:
   Symptoms are handled with three distinct clinical states: `PRESENT`, `ABSENT`, and `UNKNOWN`. Missing symptoms are never assumed to be absent.

---

## 7. Troubleshooting

- **CORS Errors in Mobile Web**: Ensure `CORS_ORIGINS` in `.env` includes your client port (e.g., `http://localhost:3000`).
- **Google Places 403 Forbidden**: Ensure that the Places API (New) is enabled in your Google Cloud Console project and billing is active.
- **Pytest Module Not Found**: Always execute tests as `python -m pytest tests/` from the repository root to ensure the root directory is on `sys.path`.
