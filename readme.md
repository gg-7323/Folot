# Folot — Intelligent Lost and Found Portal

**Folot** is a full-stack web application designed to connect people who have lost personal belongings with those who have found them. It features automated fuzzy text and AI semantic similarity matching, location/time proximity scoring, ownership claim verification, and direct messaging for safe item handovers.

---

## Key Features & Checkpoint Implementation

### 1. Foundation & Authentication
- **Backend Service:** Express + Node / Django REST Framework with JWT authentication (`/api/auth/register`, `/api/auth/login`, `/api/auth/me`).
- **Location Hierarchy:** 2-level FK structure (`City` → `Area`) covering 10 major global cities with 5 districts each.
- **Instant Demo Switcher:** 1-click account switching between student, staff, transit, and traveler accounts.

### 2. Core Posting & Search
- **FoundPost & LostPost Models:** Image upload support, public descriptions, private hidden verification details, datetime pickers, and area tags.
- **Multi-Factor Search & Filtering:** Filter by City, Area, Category, Date range, Status (Open, Claimed, Matched, Resolved), or keyword search.

### 3. The Differentiator — Matching Engine
- **Asynchronous Matching Job:** Triggers automatically whenever a Found or Lost item is posted.
- **Weighted Multi-Factor Scoring:**
  - **Fuzzy Title Text Matching (35%):** Token-sort and RapidFuzz Levenshtein distance on item names.
  - **Semantic AI Description Embeddings (40%):** Vector cosine similarity on descriptions and private details via Gemini API (or TF-IDF fallback).
  - **Location Proximity (15%):** 2-level Area match scoring.
  - **Time Window Proximity (10%):** Datetime proximity difference.
- **Automated Notifications:** Sends match alerts with confidence percentage to both post owners.

### 4. Claim & Handover Messaging
- **Ownership Claims:** Users can submit proof images and verification notes to Found item owners.
- **Claim Review:** Post creators can accept or reject claims with 1 click.
- **Direct Messaging:** Accepting a claim automatically provisions a private chat thread to arrange safe pickup.
- **Notification Polling:** REST polling endpoint for real-time notification badge updates.

---

## Architecture Diagram Overview

```
                        +---------------------------------------+
                        |        React + Vite Frontend          |
                        |   (Tailwind CSS + Lucide Icons)       |
                        +-------------------+-------------------+
                                            |
                                 REST APIs / JWT Auth
                                            |
                        +-------------------v-------------------+
                        |         Express / Django API          |
                        |              Server                   |
                        +---------+-------------------+---------+
                                  |                   |
                        +---------v-------+   +-------v---------+
                        |  Matching Task  |   | Persistent JSON |
                        |  (RapidFuzz +   |   |   / PostgreSQL  |
                        |  Gemini AI)     |   |    Database     |
                        +-----------------+   +-----------------+
```

---

## Setup & Local Development Instructions

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Environment Variables:**
   Copy `.env.example` to `.env` and set optional API keys:
   ```env
   GEMINI_API_KEY="your_gemini_api_key_here"
   JWT_SECRET="your_custom_jwt_secret"
   ```

3. **Start Development Server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

4. **Production Build:**
   ```bash
   npm run build
   npm start
   ```

---

## Future Work Roadmap (Deliberately Deferred Stretch Goals)

1. **Geo-Radius Search via PostGIS:**
   - Transition from 2-level area FKs to PostGIS point geometries with spatial indexing (`ST_DWithin`) to support continuous geo-radius distance queries (e.g. "within 500m / 2km radius").
2. **Real-Time Updates via Django Channels (WebSockets):**
   - Replace REST polling with WebSockets / Django Channels for instant typing indicators, live chat presence, and real-time pop-up notifications.
3. **CLIP-Based Visual Similarity Matching:**
   - Integrate OpenAI CLIP vision transformer models to calculate image embeddings and directly compare photos of found items against lost item photos for visual match scoring.
 
