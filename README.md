# Sustain IQ — simplified edition

**Field photos first. Sensor readings only when you have them.**

React + Python FastAPI + MySQL-compatible persistence, in a butter-and-green theme.

## The new flow

1. **Create your own account:** choose Farmer or Vendor and enter your name, email and password. No phone, location or financial information is required.
2. **Farmer: upload one or many field photos in one run (up to 30).** All selected photos are sent together for one combined comparison and report. English or Kannada output follows the workspace language. A photo is the only required observation input. The first upload creates a chilli crop record automatically; later uploads can join the same record or start a new one.
3. **Optionally add sensor readings:** soil moisture, air temperature, air humidity or soil pH. Enter any combination. Other measured readings, with units, can be pasted into optional notes. Missing values stay null; they are not replaced by invented data or zero.
4. **Follow the photo history.** Every image in a batch is saved to the crop timeline and shares the same combined batch assessment. Compare your actual uploads side by side. Optionally rename a crop or choose a suggested 5- or 10-day photo interval.
5. **When harvested, choose Ready to sell.** Only then enter available kilograms, price/kg and harvest confirmation. Pickup/quality notes are optional.
6. **Vendor: request a harvest** and contact the farmer directly. Farmers can accept, cancel or complete requests. Acceptance reserves stock; cancellation restores accepted stock.

There are **no seeded accounts, example crops, generated sensor records, fake health scores, sample marketplace listings or demo-login endpoints**. You create your own records. The plant image on the sign-in/banner is decorative brand artwork, not a farmer record. Marketplace photos come from the farmer’s actual uploads.

Upfront seed images, variety, acreage, soil type, planting dates, planned growth durations, loans and investment forms have been removed. The financial dashboard is no longer part of this simplified flow.

## Multi-photo comparison

The farmer upload accepts multiple JPG, PNG or WebP files (up to 30 images, 10 MB each). The frontend sends them to `POST /api/observations/batch`; the backend saves each image as an observation and submits the complete image set in a single Gemini request. The returned report compares shared patterns and differences across the full set. The response language is selected from the app language (`en` or `kn`). If Gemini is not configured, photos are still saved, but the app clearly reports that AI comparison was not performed.

## Run locally

Requirements: Python 3.11+ and Node 20.19+ (Node 22 recommended).

```bash
# Project root
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
cp backend/.env.example backend/.env

# Terminal 1
cd backend
uvicorn main:app --host 0.0.0.0 --port 8000
```

```bash
# Terminal 2, from project root
cd frontend
npm ci
npm run dev -- --port 3000
```

Open `http://localhost:3000`. API documentation is at `http://localhost:8000/docs`.

The local preview uses persistent SQLite at `backend/sustain_iq.db`. Uploaded images are stored in `backend/storage/`. Real data and secrets are excluded from the source archive.

## MySQL

For an existing local MySQL service, create a database named `sustain_iq`, then set `DATABASE_URL` in `backend/.env` using your own username/password:

```dotenv
DATABASE_URL=mysql+pymysql://root:YOUR_URL_ENCODED_PASSWORD@localhost:3306/sustain_iq?charset=utf8mb4
```

Restart the backend. Tables are created for a new database. `root` is the MySQL username, not the database name. A dedicated least-privilege MySQL application user is recommended for deployment. `localhost` here means the machine running FastAPI; it does not let the Arena-hosted preview access MySQL on your laptop.

Or run the supplied MySQL 8.4 + FastAPI + Nginx/React stack:

```bash
cp .env.example .env
# Set your own MySQL passwords and optional Gemini key in .env.
docker compose up --build
```

Open `http://localhost:3000`. MySQL and uploaded photos persist in Docker named volumes. Docker/MySQL configuration is included but was not executed in this workspace.

### Upgrading the previous database

A fresh installation needs no migration. If you already used the previous edition and have real observations, back up your database, stop the API and run:

```bash
cd backend
python migrate_optional_sensors.py
```

This makes sensor columns optional and adds temperature, humidity and notes while retaining existing observations. Switching from SQLite to MySQL does not migrate the data itself. Review and back up any production database before a migration; MySQL schema changes implicitly commit.

## Gemini image assessment

Set your own key in `backend/.env` and restart the API. The default model is `gemini-3.5-flash-lite`, the recommended migration target for projects moving off Gemini 2.5 Flash:

```dotenv
GEMINI_API_KEY=YOUR_OWN_KEY
GEMINI_MODEL=gemini-3.5-flash-lite
```

The Settings page includes a **Test Gemini connection** action. It checks text-generation access for the configured model; a successful connection test does not replace an actual crop-photo test. Assessment failures are logged in the backend terminal and the observation remains safely saved without a fabricated diagnosis. A working image-capable connection enables cautious observations about possible crop stress and pests, possible causes, low-risk solutions, prevention, next steps, comparison with the preceding photo and a conditional outlook. The API key stays on the server. Photos, readings and notes are sent to Gemini when assessment is enabled; obtain appropriate consent before processing real users’ data.

**Without a key**, photos and readings are saved, no image diagnosis is invented, and any sensor-only advice is distinguished from visual assessment. No missing crop age, planting date, sensor value, yield, investment or profit is inferred. A photo cannot establish a definitive pathogen/pest diagnosis or measure soil nutrients. Confirm treatment with a local agronomist or KVK.

The uploaded source archive does not contain a Gemini key, so live Gemini image results cannot be tested until you add your own key.

## Tests

```bash
python tests/test_api.py
cd frontend
npm run build
```

**Verified:** 50 isolated API checks passed, including no pre-created records, minimal account creation, role/ownership protection, photo-only upload, nullable sensors, true zero vs missing readings, invalid images, optional crop preferences, harvest confirmation, real-photo listings, vendor requests, contact visibility, stock reservation/restoration and logout.

The full browser flow also passed against a separate QA database: farmer signup → empty workspace → photo-only upload → one optional sensor → comparison → harvest listing → vendor signup → request → email contact → farmer accept/complete → mobile navigation and logout. No browser runtime errors or mobile width overflow were observed in that flow. Test records were not added to the live preview database. Production frontend build passed; Vite emits only a large-bundle advisory.

`tests/browser-smoke.mjs` is for an **isolated test environment only**. It defaults to frontend port 3001 and creates QA records. To reproduce, run a separate API on port 8001 with a separate `DATABASE_URL` and `UPLOAD_DIR`; run a second Vite server with `API_PROXY_TARGET=http://127.0.0.1:8001`, port 3001 and `--bypass-lock`. Never point this test at a real-user database.

## Boundaries before deployment

- This app records manually supplied sensor readings; it does not automatically connect to an IoT device or laboratory.
- A photo interval is a suggested schedule, not a crop-age estimate or a guaranteed harvest forecast. There are no outgoing SMS/email reminders.
- Purchase requests are not online payments, escrow, transport arrangements or identity verification. Parties agree payment, quality and pickup directly.
- Contact details are shared only between participants in a purchase request. Phone and location remain optional; email is the basic contact method.
- This is a functional MVP. Add HTTPS, rate limiting, email verification/password recovery, privacy/consent controls, private authenticated media storage, backups, monitoring and production schema migrations. Review session-token storage (currently browser localStorage), concurrent trading and agronomic guidance before public use.

## Files

- `frontend/src/main.jsx`: farmer/vendor authentication, simplified upload, history, marketplace and requests.
- `frontend/src/styles.css`: responsive butter-and-green design.
- `backend/main.py`: FastAPI, database models, optional-sensor workflow, image assessment adapter and trading.
- `backend/migrate_optional_sensors.py`: preserving upgrade for the previous schema.
- `compose.yaml`: React/Nginx + FastAPI + MySQL 8.4.
- `tests/`: isolated API and browser checks.


## Recent additions

- The workspace language switch offers English and Kannada for key navigation, marketplace, soil-photo and report controls. Some detailed agricultural guidance and older screens remain in English.
- Marketplace and buyer/purchase requests are presented together under one **Market & requests** navigation item.
- **Download report** in the marketplace toolbar exports the signed-in user's crop observations, soil-photo estimates, listings and purchase requests as CSV.
- Crop observations accept a separate optional soil photo. When Gemini is configured, the backend estimates broad visible soil appearance/likely texture and returns a confidence label and limitations. This is a visual estimate only: a photo cannot measure pH, NPK, salinity or organic carbon. Confirm with a jar test and a soil laboratory/KVK.
- The backend adds `soil_image` and `soil_analysis` columns to existing SQLite/MySQL check-in tables on startup.
