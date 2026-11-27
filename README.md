# 📜 Life ke Dohe , Khatri ke Pohe — Full-Stack Minimalist Quote App

An ultra-minimalist, high-performance, single-page web application celebrating timeless wisdom, poetic dohes, and contemporary inspiration. Built with a modern decoupled architecture: **FastAPI (Python)** backend, **SQLAlchemy** ORM with cloud **PostgreSQL**, **React 18 (Vite)** frontend, **Tailwind CSS**, **Framer Motion** micro-interactions, and **Microsoft Edge Neural Text-to-Speech (TTS)**.

---

## 🌟 Table of Contents

- [Overview](#overview)
- [Key Features in Detail](#-key-features-in-detail)
  - [1. Minimalist SPA Interface & Top-Left Navigation](#1-minimalist-spa-interface--top-left-navigation)
  - [2. Dynamic Dark-Mode Palette Engine](#2-dynamic-dark-mode-palette-engine)
  - [3. Deep Poet Neural Text-to-Speech (TTS)](#3-deep-poet-neural-text-to-speech-tts)
  - [4. Real-Time Like System & "Featured Dohe" Badging](#4-real-time-like-system--featured-dohe-badging)
  - [5. In-Place Quote Editing with Zero Data Loss](#5-in-place-quote-editing-with-zero-data-loss)
  - [6. Optimistic Instant Deletion with Safeguard Prompts](#6-optimistic-instant-deletion-with-safeguard-prompts)
  - [7. Native Multi-Platform Quote Sharing](#7-native-multi-platform-quote-sharing)
  - [8. Multi-Language & Devanagari Typography](#8-multi-language--devanagari-typography)
  - [9. Cold-Start Immunity & Optimistic UI Caching](#9-cold-start-immunity--optimistic-ui-caching)
  - [10. Resilient Cloud Database Architecture](#10-resilient-cloud-database-architecture)
- [Tech Stack](#-tech-stack)
- [Project Directory Structure](#-project-directory-structure)
- [API Reference](#-api-reference)
- [Local Development Guide](#-local-development-guide)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#1-backend-setup-fastapi)
  - [Frontend Setup](#2-frontend-setup-react--vite)
- [Production Deployment Guide](#-production-deployment-guide)
  - [Backend on Render / Railway](#backend-deployment-render--railway)
  - [Database on Supabase / Neon](#cloud-database-supabase--neon)
  - [Frontend on Vercel](#frontend-deployment-vercel)
  - [Keeping Free Backends Awake 24/7](#keeping-render-awake-247-free)
- [Environment Variables](#-environment-variables)
- [License](#-license)

---

## Overview

*"Life ke Dohe , Khatri ke Pohe"* pairs timeless philosophical literature (Kabir Das dohes, Sanskrit subhashitas, modern philosophical thoughts) with a distraction-free, aesthetically pleasing user interface. 

The application is engineered from the ground up for **extreme speed (<100ms first paint)**, **fluid typography**, **dynamic visual atmosphere**, and **uncompromised cloud data persistence**.

---

## 🚀 Key Features in Detail

### 1. Minimalist SPA Interface & Top-Left Navigation
- **Zero Page Reloads**: Powered by React Single-Page Application (SPA) architecture with state managed seamlessly through the custom `useQuotes` hook.
- **Hero Title**: *"Life ke Dohe , Khatri ke Pohe"* is framed in high-contrast serif typography with ambient badge accents.
- **Center Hero Card**: Focuses exclusively on the quote text, author attribution, category pill, and an interactive micro-toolbar.
- **Center-Aligned Primary Action**: A prominent `"Next Quote"` button with glowing active/hover micro-states sits directly beneath the quote.
- **Top-Left Header Dropdown**: The homepage eliminates clutter by housing secondary operations (*"View All Quotes"* and *"Add New Quote"*) inside a discreet top-left glassmorphic dropdown menu.

### 2. Dynamic Dark-Mode Palette Engine
Every time a new quote is loaded (via the "Next Quote" button, deletion, or manual addition), the application smoothly interpolates across curated high-contrast dark-mode palettes:
- **Emerald Dohe**: Deep emerald to dark slate gradients with mint glows.
- **Violet Pohe**: Royal purple to indigo gradients with soft violet hues.
- **Amber Sunset**: Warm amber and burnt orange tones reminiscent of dusk.
- **Cyan Breeze**: Deep cyan to midnight navy oceanic hues.
- **Rose Gold**: Rose quartz and crimson gradients.
- **Indigo Dusk**: Classic midnight indigo and charcoal dark mode.

Each palette dynamically recalculates ambient background glow orbs, border highlights, button fills, text accent colors, and background watermark quote marks using CSS transitions and Framer Motion.

### 3. Deep Poet Neural Text-to-Speech (TTS)
Experience quotes recited like a recitation by a professional poet or classical narrator:
- **Microsoft Edge Neural Voice API**: Streams high-fidelity neural audio directly from the backend endpoint (`GET /quotes/{id}/tts`).
- **Smart Script Detection**:
  - **Devanagari (Hindi / Sanskrit)**: Automatically routes to `hi-IN-MadhurNeural` (a deep, baritone Indian narrator) with modified tempo (`-8%`) and pitch tuning (`-6Hz`) for classical meter pacing.
  - **English / Hinglish**: Automatically routes to `en-IN-PrabhatNeural` with contemplative pacing (`-12% rate`, `-10Hz pitch`).
- **Resilient Client-Side Fallback**: If the server audio stream is unreachable or offline, the client seamlessly falls back to the browser's native Web Speech API tuned with a deep pitch (`0.75 - 0.85`) and slowed cadence.
- **Animated Audio State**: Features dynamic audio playback states, a spinning loader during stream synthesis, and one-click play/pause toggles.

### 4. Real-Time Like System & "Featured Dohe" Badging
- **Interactive Heart Button**: Users can like any quote directly from the homepage card or inside the collection browser.
- **Optimistic Counter**: Like counts increment immediately in the UI while syncing with `POST /quotes/{id}/like` in the background.
- **Local Persistence**: Remembers which quotes the current user has liked using `localStorage` (`liked_quotes_ids`), highlighting active heart states across sessions.
- **🔥 "Featured Dohe" Badge**: Any quote that accumulates 20 or more likes automatically receives a gold-and-orange fiery `"Featured Dohe"` badge above the card.
- **Smart Sorting**: The collection modal allows one-click toggling between **"Most Liked"** (curated by popularity) and **"Newest"** (chronological order).

### 5. In-Place Quote Editing with Zero Data Loss
- **Hero & Modal Edit Triggers**: Pencil icon available directly on the main card toolbar as well as on every quote row inside the collection modal.
- **Pre-Populated Edit Modal (`EditQuoteModal.jsx`)**: Instantly opens a glassmorphic form pre-filled with the quote's text, author, and category.
- **Safe Cloud Persistence (`PUT /quotes/{id}`)**: Updates text, author, and category in PostgreSQL without altering like counts or resetting foreign IDs.
- **Optimistic State Propagation**: Immediately updates the current viewing quote and all matching references in the active list.

### 6. Optimistic Instant Deletion with Safeguard Prompts
- **Instant UI Response**: Deleting a quote removes it from the screen in <100ms. If the currently displayed quote is deleted, the app automatically transitions to another random quote.
- **Confirmation Safeguard**: Prompts the user (`window.confirm`) to prevent accidental deletions.
- **Background Database Synchronization**: Issues an asynchronous `DELETE /quotes/{id}` request to the backend.

### 7. Native Multi-Platform Quote Sharing
- **Web Share API**: On mobile devices and supported modern desktop browsers, clicking **Share** triggers the operating system's native share sheet (WhatsApp, Instagram, Telegram, Messages, AirDrop, etc.).
- **Automatic Fallbacks**: If native sharing is unsupported, the quote text and author are automatically formatted and copied to the system clipboard with an animated confirmation toast, while simultaneously opening a ready-to-post Twitter/X intent window.

### 8. Multi-Language & Devanagari Typography
- **Universal UTF-8 Support**: Full support for English, Hindi (हिन्दी), Sanskrit (संस्कृतम्), Urdu (اردو), Hinglish, Marathi, and international languages.
- **Authentic Font Stacks**: Integrated Google Fonts (`Noto Serif Devanagari`, `Rozha One`, `Playfair Display`, `Outfit`) tailored for rendering Devanagari ligatures and poetic line breaks cleanly.
- **Multi-Lingual Category Suggestions**: Quick one-click category chips (`हिंदी दोहे`, `संस्कृत श्लोक`, `Life`, `Minimalism`, `Inspiration`, `Urdu Shayari`) in both the Add and Edit modals.

### 9. Cold-Start Immunity & Optimistic UI Caching
- **Instant First Paint (<100ms)**: Free-tier cloud hosts (such as Render) suspend inactive containers after 15 minutes. To eliminate the 40-second blank loading screen, the frontend initializes with high-quality bundled fallback quotes instantly.
- **Silent Background Wake-Up**: While the user is already reading and interacting with the initial quote, the client silently pings the backend in the background.
- **Adaptive Timeouts**: Network requests include strict 4-5 second timeouts so interactions never freeze when the backend is waking up.

### 10. Resilient Cloud Database Architecture
- **Dual SQLite & PostgreSQL Support**: Works out of the box with zero setup using local SQLite (`quotes.db`) during development, and automatically connects to cloud PostgreSQL (Supabase, Neon, Render Postgres) in production when `DATABASE_URL` is provided.
- **Postgres URL Normalization**: Automatically converts legacy `postgres://` connection strings to `postgresql://` required by SQLAlchemy 2.0+.
- **Auto-Migration with `AUTOCOMMIT`**: Safe DDL statements run on startup (`ALTER TABLE quotes ADD COLUMN IF NOT EXISTS likes INTEGER DEFAULT 0;`) inside non-locking transaction contexts to prevent deployment timeouts.
- **Primary Key Sequence Self-Healing**: Automatically synchronizes PostgreSQL serial sequences (`setval(pg_get_serial_sequence...)`) on startup and upon insert retries, preventing duplicate key errors.

---

## 💻 Tech Stack

### Frontend
- **Framework**: [React 18](https://react.dev/) via [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) with custom glassmorphism, typography, and animation utilities
- **Animations**: [Framer Motion](https://www.framer.com/motion/) (modal entries, quote cross-fades, heart pop effects)
- **Icons**: [Lucide React](https://lucide.dev/)
- **HTTP Client**: [Axios](https://axios-http.com/) with configured timeouts
- **Fonts**: Playfair Display, Noto Serif Devanagari, Rozha One, Outfit

### Backend
- **Framework**: [FastAPI](https://fastapi.tiangolo.com/) (Python 3.10+)
- **ASGI Server**: [Uvicorn](https://www.uvicorn.org/)
- **ORM**: [SQLAlchemy 2.0+](https://www.sqlalchemy.org/)
- **Data Validation**: [Pydantic v2](https://docs.pydantic.dev/)
- **Text-to-Speech Engine**: [edge-tts](https://github.com/rany2/edge-tts) (Microsoft Azure Cognitive Neural Voices)
- **Database**: SQLite (Local) / PostgreSQL with [psycopg2-binary](https://pypi.org/project/psycopg2-binary/) (Production)

---

## 📁 Project Directory Structure

```text
quote-app/
├── .gitignore                   # Root Git ignore rules
├── README.md                    # Comprehensive technical documentation
│
├── backend/                     # FastAPI Backend Application
│   ├── database.py              # SQLAlchemy engine, session maker, & PostgreSQL URL normalization
│   ├── models.py                # Quote database model (id, text, author, category, likes, created_at)
│   ├── schemas.py               # Pydantic validation schemas (Create, Update, Response)
│   ├── seed.py                  # Initial bilingual dohes & wisdom quote seeder
│   ├── main.py                  # FastAPI routers, CORS, startup auto-migration, & TTS endpoint
│   ├── requirements.txt         # Production Python dependencies
│   ├── Procfile                 # Production web server process runner for Render/Railway
│   └── .gitignore
│
└── frontend/                    # React (Vite) Single Page Application
    ├── public/
    ├── src/
    │   ├── components/
    │   │   ├── HeaderDropdown.jsx   # Top-left glassmorphic navigation dropdown
    │   │   ├── QuoteDisplay.jsx     # Center hero display, header, and action toolbar
    │   │   ├── ControlButtons.jsx   # Center-aligned glowing "Next Quote" button
    │   │   ├── QuoteListModal.jsx   # Full collection modal with search, sort, & actions
    │   │   ├── AddQuoteModal.jsx    # New quote creation form with multi-language tags
    │   │   └── EditQuoteModal.jsx   # In-place quote editing modal
    │   ├── hooks/
    │   │   └── useQuotes.js         # Custom hook managing state, caching, TTS, likes, & API calls
    │   ├── utils/
    │   │   └── palettes.js          # Dynamic dark-mode color theme definitions
    │   ├── App.jsx                  # Root application container & ambient canvas
    │   ├── main.jsx                 # React DOM entry point
    │   └── index.css                # Tailwind directives & glassmorphic styles
    ├── index.html               # HTML5 document with preloaded Google Fonts
    ├── vite.config.js           # Vite configuration & development proxy
    ├── tailwind.config.js       # Custom font families, animations, and keyframes
    ├── postcss.config.js        # PostCSS pipeline
    ├── vercel.json              # Vercel SPA routing rewrite configuration
    ├── package.json             # NPM dependencies & scripts
    └── .gitignore
```

---

## 📡 API Reference

Interactive Swagger documentation is available locally at `http://127.0.0.1:8000/docs` and on your deployed backend at `https://<your-backend>.onrender.com/docs`.

### Endpoints Summary

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Health check and API status |
| `GET` | `/quotes/random` | Returns a single random quote |
| `GET` | `/quotes` | Returns all quotes (supports `?category=` and `?sort_by=newest\|likes`) |
| `GET` | `/quotes/popular` | Returns top quotes ranked by like count (supports `?limit=5`) |
| `POST` | `/quotes` | Creates and persists a new quote |
| `PUT` | `/quotes/{quote_id}` | Updates an existing quote's text, author, or category |
| `POST` | `/quotes/{quote_id}/like` | Increments the like count for a specific quote |
| `GET` | `/quotes/{quote_id}/tts` | Streams deep neural MP3 voice narration (`audio/mpeg`) |
| `DELETE`| `/quotes/{quote_id}` | Permanently deletes a quote by ID |

### Sample Payloads

#### Create Quote (`POST /quotes`)
```json
{
  "text": "पोथी पढ़ि पढ़ि जग मुआ, पंडित भया न कोय । ढाई आखर प्रेम का, पढ़े सो पंडित होय ॥",
  "author": "कबीर दास",
  "category": "हिंदी दोहे"
}
```

#### Edit Quote (`PUT /quotes/{id}`)
```json
{
  "text": "Simplicity is the ultimate sophistication.",
  "author": "Leonardo da Vinci",
  "category": "Minimalism"
}
```

#### Quote Response Schema
```json
{
  "id": 1,
  "text": "Life ke Dohe, Khatri ke Pohe: Life is best enjoyed with warm tea, delicious pohe, and timeless wisdom.",
  "author": "Khatri Ji",
  "category": "Life",
  "likes": 42,
  "created_at": "2026-09-10T12:00:00.000000"
}
```

---

## 🛠️ Local Development Guide

### Prerequisites
- **Python**: 3.10 or higher
- **Node.js**: 18.0 or higher
- **Git**

### 1. Backend Setup (FastAPI)
```bash
# Navigate to backend directory
cd backend

# Create and activate virtual environment
# Windows (PowerShell):
python -m venv venv
.\venv\Scripts\activate
# macOS/Linux:
# python3 -m venv venv
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run development server
uvicorn main:app --reload --port 8000
```
- Local API will be running at: `http://127.0.0.1:8000`
- Interactive OpenAPI Docs: `http://127.0.0.1:8000/docs`

### 2. Frontend Setup (React + Vite)
Open a new terminal:
```bash
# Navigate to frontend directory
cd frontend

# Install NPM dependencies
npm install

# Start Vite development server
npm run dev
```
- Open `http://localhost:5173` in your browser.
- In local development, requests to `/api/*` are automatically proxied to `http://127.0.0.1:8000` via `vite.config.js`.

---

## 🌐 Production Deployment Guide

### Backend Deployment (Render / Railway)
1. Push this repository to your GitHub account.
2. In [Render Dashboard](https://dashboard.render.com), click **New +** -> **Web Service**.
3. Connect your repository and configure:
   - **Name**: `quote-app-backend`
   - **Root Directory**: `backend`
   - **Language / Runtime**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`
   - **Plan**: Free ($0)
4. Add the `DATABASE_URL` environment variable pointing to your cloud PostgreSQL database (see below).
5. Click **Create Web Service**. Note your deployed URL (e.g., `https://quote-app-backend.onrender.com`).

### Cloud Database (Supabase / Neon)
To ensure quotes persist forever without being wiped when the free web container restarts:

#### Option A: Supabase (Free Tier)
1. Create a project at [supabase.com](https://supabase.com).
2. Click **Connect** (top bar) -> Select the **Transaction Pooler** / **URI** tab.
3. Copy the connection string:
   ```text
   postgresql://postgres.<project-id>:<password>@aws-0-<region>.pooler.supabase.com:6543/postgres
   ```
4. If your password contains special characters (like `@`), URL-encode them (e.g. `@` becomes `%40`).
5. Add this string as `DATABASE_URL` in your Render Environment settings.

#### Option B: Neon.tech (Serverless Postgres)
1. Create a project at [neon.tech](https://neon.tech).
2. Copy the connection string directly from the dashboard:
   ```text
   postgresql://<user>:<password>@<endpoint>.neon.tech/neondb?sslmode=require
   ```
3. Add this string as `DATABASE_URL` in your Render Environment settings.

### Frontend Deployment (Vercel)
1. In [Vercel Dashboard](https://vercel.com), click **Add New...** -> **Project**.
2. Import your GitHub repository.
3. In project setup:
   - **Root Directory**: Click *Edit* and select **`frontend`**.
   - **Framework Preset**: `Vite` (automatically detected).
4. Under **Environment Variables**, add:
   - **Name**: `VITE_API_URL`
   - **Value**: `https://<your-backend-name>.onrender.com`
5. Click **Deploy**. Vercel will build the frontend and serve it with global edge CDN caching.

### Keeping Render Awake 24/7 (Free)
Free-tier Render web services spin down after 15 minutes of inactivity. To keep your API hot and responsive at all times:
1. Create a free account at [cron-job.org](https://cron-job.org/) or [UptimeRobot](https://uptimerobot.com/).
2. Create a monitoring job targeting your backend root endpoint:
   - **URL**: `https://<your-backend-name>.onrender.com/`
   - **Interval**: Every **10 minutes**
3. This sends a lightweight heartbeat request every 10 minutes, preventing container sleep.

---

## 🔑 Environment Variables

| Variable | Scope | Required | Description | Example |
| :--- | :--- | :--- | :--- | :--- |
| `DATABASE_URL` | Backend | Recommended | Connection string for PostgreSQL database | `postgresql://user:pass@pooler.supabase.com:6543/postgres` |
| `PORT` | Backend | Auto-set | Port assigned by hosting provider | `8000` |
| `VITE_API_URL` | Frontend | Production | Base URL of the deployed FastAPI backend | `https://quote-app-backend.onrender.com` |

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
