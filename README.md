# CivicPulse AI

> **Turn everyday problems into actionable, prioritized civic intelligence reports.**

CivicPulse AI is a full-stack AI-powered civic issue reporting and municipal intelligence platform. It converts unstructured citizen observations (text descriptions, photos, and GPS coordinates) into structured, categorized, and prioritized municipal action reports using Google Gemini (`gemini-1.5-flash`) with multimodal image support, backed by a deterministic rule-engine fallback so the platform stays functional without an API key.

---

## Problem Statement

Citizens frequently encounter civic infrastructure issues such as potholes, garbage accumulation, broken streetlights, water leaks, blocked drains, and public safety hazards. Existing complaint portals are cumbersome, require specialized municipal classification knowledge, lack transparent priority scoring, and fail to prevent duplicate reports.

## Solution

Citizens submit complaints in natural language (with optional photo and GPS coordinates). CivicPulse AI automatically:

1. Classifies the issue into a municipal category and subcategory (supporting both text and base64 image analysis via Gemini).
2. Assesses severity (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), confidence score, public impact, and recommended action.
3. Computes a transparent **Smart Priority Score (10–100)** with a human-readable rationale.
4. Checks for duplicate open issues within **500 meters** (Haversine distance) or with overlapping description keywords in the same area/category.
5. Generates a formal **Municipal Incident Dossier (`CP-YYYY-XXXXX`)** routed to the responsible department.

---

## Architecture & System Design

```mermaid
graph TD
    A[Citizen User] -->|Natural Language + GPS + Photo| B[React / Vite Frontend]
    B -->|POST /api/analyze| C[Express REST API Backend]
    C -->|API Key Configured?| D{Gemini API Key Available?}
    D -->|Yes| E[Google Gemini 1.5 Flash]
    D -->|No / Error| F[Deterministic Rule-Engine Fallback]
    E --> G[Structured Intelligence Output]
    F --> G
    G --> H[Duplicate Detection Service]
    H --> I[Priority Scoring Engine 10-100]
    I --> J[Mongoose / MongoDB]
    J --> K[Municipal Admin Dashboard]
    J --> L[Community Analytics & Hotspots]
    J --> M[Community Feed & Issue Tracker]
```

---

## Core Features

### 1. Landing Page
- Live civic stats fetched from the backend: total issues reported, resolved issues, in-progress/active complaints, and resolution rate.
- Guided workflow overview and issue category catalog (`Road Damage`, `Waste Management`, `Streetlight`, `Water & Drainage`, `Public Safety`, `Public Infrastructure`, `Parks & Public Spaces`, `Other`).

### 2. AI-Powered Issue Reporter
- Natural-language problem description textarea with manual category override or **Auto Detect**.
- Browser Geolocation API support for latitude/longitude capture and landmark input.
- Image upload with preview (sent as base64 data URI, JSON limit `15mb`).
- Quick demo mode (**"Try Demo Issue"**) for rapid evaluation.

### 3. Multi-Layer AI Analysis & Priority Scoring
- Produces structured JSON: `category`, `subcategory`, `severity`, `confidence`, `publicImpact`, `recommendedDepartment`, `suggestedAction`, `summary`, `priorityScore`, `priorityLevel`, `priorityReasoning`, and `duplicateRisk`.
- **Smart Priority Score (10–100)** calculated deterministically:
  - **Severity base**: `LOW` (30), `MEDIUM` (55), `HIGH` (80), `CRITICAL` (95)
  - **Category modifier**: up to `+12` (e.g., `Public Safety` +12, `Road Damage` / `Water & Drainage` +8)
  - **Sensitive/high-traffic zone keywords**: `+4` per match (capped at `+15`), covering terms like `school`, `hospital`, `bus stop`, `highway`, `junction`, `children`, `elderly`, `accident`, `exposed wire`, etc.
  - **Duplicate density boost**: `+5` per similar report (capped at `+15`)
  - **Levels**: `LOW` (< 45), `MEDIUM` (45–69), `HIGH` (70–84), `CRITICAL` (≥ 85)
- **Automatic Fallback Engine**: Seamlessly switches to keyword/regex classification when `GEMINI_API_KEY` / `AI_API_KEY` is missing, placeholder, or errors out.

### 4. Duplicate Report Detector
- Scans open issues (`PENDING`, `ACKNOWLEDGED`, `IN_PROGRESS`) in the same category or `Other`.
- Flags matches within **500m** using the Haversine formula, or with **2+ shared description keywords** (>3 characters) in the same category or overlapping area.
- Returns `duplicateRisk` (`NONE`, `MEDIUM`, `HIGH`) and up to 5 matched issues in a warning modal.

### 5. Official Municipal Report Generator
- Formats structured dossiers (`CP-YYYY-XXXXX`) with copy-to-clipboard and download support.

### 6. Community Feed
- Browse, search, and filter publicly submitted civic reports with direct jump-to-tracking.

### 7. Real-Time Issue Tracker
- Lookup issues by formatted `issueId` (e.g., `CP-2026-00101`) or MongoDB `_id` with progress status visualization.

### 8. Community Analytics & Hotspots Dashboard
- KPI summary cards and interactive Recharts visualizations (by category, status, severity, and 7-day trend).
- Geographic hotspot aggregation (top 10 locations by volume and high/critical count).
- Automated trend insights served from `/api/dashboard/insights`.

### 9. Municipal Admin Control Center
- Search, filter, and sort all reported issues (`newest`, `oldest`, `priority`, `severity`).
- Update department assignment and transition issue status across `PENDING`, `ACKNOWLEDGED`, `IN_PROGRESS`, `RESOLVED`, and `REJECTED`, or delete records.

### 10. Multilingual Support (English & Tamil)
- Instant **EN / தமிழ்** toggle powered by React Context (`LanguageContext`) and `utils/translations.js`.

---

## Tech Stack

- **Frontend**: React 18, Vite 5, Tailwind CSS 3, Axios, Lucide React, Recharts, Canvas Confetti
- **Backend**: Node.js, Express 4, Mongoose 8, `@google/generative-ai` (`gemini-1.5-flash`), CORS, Dotenv
- **Database**: MongoDB with automatic fallback (`MONGODB_URI` → local MongoDB → `mongodb-memory-server` v7.0.3)
- **Localization**: React Context API (English & Tamil)

---

## Project Structure

```text
civicpulse-ai/
├── package.json                  # Root build/start scripts (used for Render)
├── vercel.json                   # Vercel multi-build deployment config
├── backend/
│   ├── .env.example              # Environment variable template
│   ├── package.json
│   ├── server.js                 # Express server, routes, auto-seed, static dist serving
│   ├── config/
│   │   └── db.js                 # MongoDB Atlas -> local -> MongoMemoryServer fallback
│   ├── models/
│   │   └── Issue.js              # Mongoose schema & indexes
│   ├── routes/
│   │   ├── analyze.js            # POST /api/analyze
│   │   ├── issues.js             # CRUD, duplicate check, status updates
│   │   └── dashboard.js          # Stats, aggregations, and insights
│   ├── services/
│   │   ├── aiService.js          # Gemini 1.5 Flash + rule-based fallback
│   │   ├── duplicateService.js   # Haversine 500m & keyword duplicate detection
│   │   ├── insightsService.js    # Automated analytics insights
│   │   └── priorityService.js    # Transparent 10-100 priority scoring engine
│   └── utils/
│       └── seed.js               # 10 sample Coimbatore civic issue records
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js            # Dev server on port 3000 with /api proxy to :5001
    ├── tailwind.config.js
    ├── postcss.config.js
    └── src/
        ├── App.jsx
        ├── main.jsx
        ├── index.css
        ├── context/
        │   └── LanguageContext.jsx
        ├── services/
        │   └── api.js            # Axios API client
        ├── utils/
        │   └── translations.js   # EN / TA translations
        ├── components/           # Navbar, Footer, IssueCard, modals, badges, Charts/
        └── pages/                # Landing, Report, Feed, Track, Dashboard, Admin
```

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Service status and active AI engine (`Gemini AI Active` or fallback) |
| `POST` | `/api/analyze` | Analyze description (and optional image/location), compute priority, check duplicates |
| `POST` | `/api/issues/check-duplicate` | Check open issues for potential geographic or keyword duplicates |
| `POST` | `/api/issues` | Create a new civic issue report (generates `CP-YYYY-XXXXX`) |
| `GET` | `/api/issues` | List issues with query filters: `search`, `category`, `status`, `severity`, `department`, `sortBy`, `page`, `limit` |
| `GET` | `/api/issues/:id` | Retrieve a single issue by `issueId` or MongoDB `_id` |
| `PATCH` | `/api/issues/:id/status` | Update `status` (`PENDING`, `ACKNOWLEDGED`, `IN_PROGRESS`, `RESOLVED`, `REJECTED`) and/or `recommendedDepartment` |
| `DELETE` | `/api/issues/:id` | Delete an issue by `issueId` or MongoDB `_id` |
| `GET` | `/api/dashboard/stats` | Aggregated KPI metrics, category/status/severity distributions, 7-day trend, and top 10 hotspots |
| `GET` | `/api/dashboard/insights` | Generated trend insights from current database records |

---

## Environment Variables

Create `backend/.env` (see [backend/.env.example](backend/.env.example)):

```env
PORT=5001
MONGODB_URI=mongodb://127.0.0.1:27017/civicpulse_ai
GEMINI_API_KEY=your_gemini_api_key_here
AI_API_KEY=your_gemini_api_key_here
```

- **`PORT`**: Defaults to `5001` in `backend/server.js`, matching the Vite dev proxy in `frontend/vite.config.js`. If you change it (note `backend/.env.example` sets `PORT=5000`), update the proxy target in `frontend/vite.config.js` accordingly.
- **`MONGODB_URI`**: Optional. Connection attempts run in order: `MONGODB_URI` → local `mongodb://127.0.0.1:27017/civicpulse_ai` → in-memory `MongoMemoryServer` (MongoDB `7.0.3`).
- **`GEMINI_API_KEY` / `AI_API_KEY`**: Optional. Either variable enables Gemini; omitting both activates the deterministic rule-engine fallback.

---

## Running Locally

### 1. Backend
```bash
cd backend
npm install
npm start
```
On startup, the backend connects to MongoDB (or starts `MongoMemoryServer`) and automatically seeds 10 sample Coimbatore civic issues if the database is empty. You can also run the seed script manually:
```bash
cd backend
npm run seed
```
Health check: [http://localhost:5001/api/health](http://localhost:5001/api/health)

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```
Open [http://localhost:3000](http://localhost:3000). API requests to `/api/*` are proxied to `http://localhost:5001`.

---

## Production Build & Deployment

### Single-Service Deployment (e.g., Render)
Root [package.json](package.json) provides combined scripts that build the React frontend and serve `frontend/dist` directly from Express:
```bash
npm run build   # Installs frontend deps and builds frontend/dist
npm start       # Starts backend/server.js (serves /api/* and frontend/dist)
```

### Vercel
[vercel.json](vercel.json) is configured to build `backend/server.js` with `@vercel/node` (routing `/api/*`) and `frontend/package.json` with `@vercel/static-build` (outputting `dist`).

---

## Future Roadmap

- Government WhatsApp & Voice Bot integration
- Image-based computer vision damage severity scoring
- Interactive GIS heatmap layering (Leaflet / Mapbox)
- Citizen trust & community upvoting system
- Automated SLA department routing escalations
