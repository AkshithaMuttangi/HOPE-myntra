# HOPE — Myntra for Bharat

> **Heritage & Optimal Profile Engine** — Regional festival personalization, cohort-based AI size recommendations, explainable pre-purchase confidence scoring, and interactive Fashion Wrapped storytelling built for Tier 2/3 Indian shoppers.

---

## Overview

Online fashion shoppers in emerging Indian markets face three core barriers:
1. **Cultural Blindness:** Static, metro-centric storefronts overlook regional festival calendars, local languages, and ethnic preferences.
2. **Sizing Ambiguity & High Returns:** Generic size charts fail to account for brand fit variations and shopper body profiles, driving fit-related returns.
3. **Low Pre-Purchase Trust:** Standard star ratings lack transparent, demographic-backed proof explaining *why* a product fits or suits a shopper.

**HOPE** solves this through a three-tier architecture combining a **Next.js** storefront, an **Express.js** API gateway (with MongoDB + local JSON fallback), and a **FastAPI** machine learning microservice.

---

## Key Features

### 1. Culture Mode & Dynamic Festival Engine (`/region-setup`, `/home`)
- Explicit onboarding captures the shopper's **state**, **preferred festivals**, and **language**.
- Dynamically switches the homepage between **Culture Mode** (regional festival hero banners, themed gradients, countdowns, and curated ethnic feeds) and **Normal Mode** based on active festival calendars.

### 2. AI Size Recommendation (`/product/[id]`, `/api/size-confidence`)
- Automatically computes and pre-selects the optimal garment size using body profile bands (`gender`, `heightBand`, `weightBand`, `bodyType`, `preferredFit`).
- Uses a **4-tier cold-start fallback pipeline**:
  `Exact Product` → `Same Brand` → `Same Category` → `Standard Size Chart`
- Surfaces calibrated confidence tiers (`Very High Confidence`, `High Confidence`, `Good Confidence`, `Estimated Recommendation`, `New Arrival`) without fabricating statistics when cohort data is sparse.

### 3. Explainable Community Confidence Card (`/api/confidence/:productId`, `ai-service`)
- Encodes user attributes (10 states, 4 styles, scaled budget, 8 categories, 8 brands, 17 festivals) into a **48-dimensional feature vector** using one-hot and multi-hot encoding with `StandardScaler`.
- Runs **Cosine-Similarity KNN (`k=15`)** over a reproducible synthetic dataset (`200` users, `100` products, `seed=42`) to locate behavioral twin shoppers.
- Evaluates cohort retention across a **4-tier fallback hierarchy** (`exact_product` → `same_category_brand` → `same_category` → `broad_cohort` with minimum-support checks) and computes a **0–100 Community Confidence Score**:
  - **40%** Cohort Retention
  - **20%** Product Rating
  - **15%** Regional Relevance (exact state / zone matching)
  - **15%** Festival Relevance
  - **10%** Size-Fit Success Rate
- Renders factor breakdowns, community insights, styling tips, and human-readable explanations inside an interactive confidence card.

### 4. AI Fashion Wrapped (`/wrapped`)
- Interactive **8-slide** story experience inspired by Spotify Wrapped / Instagram Stories, animated with Framer Motion.
- Displays **Style DNA**, **Signature Color Palette**, **Celebration Journey**, **Brand Chemistry**, **Year in Numbers**, **Fashion Highlights**, and a shareable summary card with confetti animations powered by a deterministic client-side style engine (`wrappedDemoData.ts`).

---

## Architecture

```text
┌────────────────────────────┐
│   Frontend (Next.js 16)    │  Port 3000
│   React 19 · TS · Redux    │
│   Tailwind v4 · Framer     │
└─────────────┬──────────────┘
              │ REST (JSON)
              ▼
┌────────────────────────────┐
│  Backend Gateway (Express) │  Port 5000
│  Auth · Profiles · Catalog │
│  Sizing & Cohort Services  │
└──────┬──────────────┬──────┘
       │              │ HTTP (Axios)
       │              ▼
       │    ┌───────────────────────────┐
       │    │   ML Service (FastAPI)    │  Port 8000
       │    │   Scikit-learn · Pandas   │
       │    │   48D Vector · KNN (k=15) │
       │    └───────────────────────────┘
       ▼
┌────────────────────────────┐
│ Storage Layer              │
│ MongoDB (Mongoose) OR      │
│ Local JSON (`backend/data`)│
└────────────────────────────┘
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS v4, Framer Motion 12, Redux Toolkit, Lucide React |
| **Backend** | Node.js (ESM), Express 4, Axios, CORS, Dotenv |
| **ML Service** | Python, FastAPI, Uvicorn, Pydantic, Scikit-learn (`NearestNeighbors`, `StandardScaler`), Pandas, NumPy |
| **Database** | MongoDB (via Mongoose 8) with automatic local JSON file fallback (`backend/data/*.json`) |

---

## Project Structure

```text
HOPE-myntra/
├── ai-service/
│   ├── main.py                  # FastAPI server, 48D encoder, KNN (k=15), confidence scorer
│   └── requirements.txt         # FastAPI, Uvicorn, Pydantic
├── backend/
│   ├── data/                    # Local JSON datasets (users, products, purchases, festivals, profiles, returns)
│   ├── services/
│   │   ├── cohortAggregationService.js
│   │   ├── confidenceEngine.js
│   │   └── recommendationService.js
│   ├── db.js                    # Dual-mode Mongoose / local JSON database adapter
│   ├── seed.js                  # Database seeder
│   ├── server.js                # Express API server (Port 5000)
│   └── package.json
└── frontend/
    ├── src/
    │   ├── app/
    │   │   ├── page.tsx                 # Login
    │   │   ├── region-setup/page.tsx    # State, festival & language onboarding
    │   │   ├── home/page.tsx            # Personalized Culture Mode homepage
    │   │   ├── product/[id]/page.tsx    # PDP with AI Size Rec & Confidence Card
    │   │   └── wrapped/
    │   │       ├── page.tsx             # 8-slide Fashion Wrapped story UI
    │   │       └── wrappedDemoData.ts   # Client-side style insights generator
    │   ├── components/confidence/       # Modular Confidence Card UI components
    │   └── store/store.ts               # Redux Toolkit store
    └── package.json
```

---

## Getting Started

### Prerequisites
- **Node.js** `v18+` and **npm**
- **Python** `3.10+` and **pip**
- *(Optional)* **MongoDB** URI — if `MONGODB_URI` is not set, the backend automatically uses the local JSON files in `backend/data/`.

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd HOPE-myntra
```

### 2. Start the Python ML Service (`ai-service`)
```bash
cd ai-service
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# macOS / Linux:
# source venv/bin/activate

pip install -r requirements.txt
pip install scikit-learn pandas numpy
uvicorn main:app --host 0.0.0.0 --port 8000
```
Verify the service is running at `http://localhost:8000/health`.

### 3. Start the Express Backend (`backend`)
Open a new terminal:
```bash
cd backend
npm install
```
*(Optional)* Create a `.env` file in `backend/` if you want custom configuration:
```env
PORT=5000
AI_SERVICE_URL=http://localhost:8000
# MONGODB_URI=mongodb://localhost:27017/hope_myntra
```
Seed data (if needed) and start the server:
```bash
npm run seed   # optional: populates initial data
npm run dev
```
The backend will run at `http://localhost:5000`.

### 4. Start the Next.js Frontend (`frontend`)
Open a new terminal:
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:3000` in your browser.



---

## Contributors
- **Akshitha Muttangi**
- **Raga Hasini Kalluri**
