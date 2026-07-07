# CareerPilot AI

An AI-powered career mentor for students: discover a suitable career path, find your
real skill gaps, get a week-by-week roadmap, and track progress until you're
internship-ready.

## Status

**Module 1 — Project scaffolding + Landing Page.** Static frontend only. Backend
is a bare Flask skeleton with a health-check route. No auth, database, or AI calls yet —
those are separate modules, built one at a time.

## Tech Stack

| Layer | Choice |
|---|---|
| Frontend (now) | HTML, CSS, JavaScript |
| Frontend (planned) | React.js + Tailwind CSS |
| Backend | Python + Flask |
| Database | Firebase Firestore |
| Auth | Firebase Authentication |
| File storage | Firebase Storage |
| AI | Gemini API |
| Hosting | Google Cloud Run |

## Project Structure

```
careerpilot-ai/
├── frontend/
│   ├── index.html          # landing page (Module 1)
│   ├── login.html          # planned — Module 2
│   ├── signup.html         # planned — Module 2
│   ├── dashboard.html       # planned — Module 5
│   ├── roadmap.html         # planned — Module 4
│   ├── profile.html         # planned — Module 3
│   ├── css/
│   │   ├── variables.css    # design tokens (light + dark theme)
│   │   └── main.css
│   └── js/
│       ├── theme.js         # dark/light mode toggle
│       └── main.js          # scroll-reveal, page interactions
├── backend/
│   ├── app.py                # Flask entrypoint + health check
│   ├── routes.py             # planned — API routes as modules land
│   ├── ai.py                  # planned — Gemini integration
│   ├── auth.py                 # planned — Firebase Auth verification
│   ├── database.py             # planned — Firestore access layer
│   ├── requirements.txt
│   └── .env.example
├── docs/
├── .gitignore
└── README.md
```

## Running Module 1 locally

**Frontend** — no build step yet, it's static:

```bash
cd frontend
python3 -m http.server 5500
# open http://localhost:5500
```

**Backend**:

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then fill in real keys once you have them
python3 app.py
# health check: http://localhost:5000/api/health
```

## Design system

Theme tokens live in `frontend/css/variables.css`. Light theme follows the
brief (blue & white, Apple/Material-inspired); dark theme is a first-class
alternative, toggled client-side and persisted in `localStorage`. Every new
page and component should read colors from these variables — never hardcode
a hex value elsewhere.

## Roadmap

- [x] Module 1 — Scaffolding + Landing Page
- [ ] Module 2 — Firebase Auth (signup/login/logout)
- [ ] Module 3 — User Profile
- [ ] Module 4 — AI Career Recommendation + Skill Gap Analysis
- [ ] Module 5 — Personalized Roadmap + Dashboard
- [ ] v2 — Resume Analyzer
- [ ] v3 — Interview Simulator
- [ ] v4 — Project Recommendation Engine
- [ ] v5 — Certification Recommendation Engine
- [ ] v6 — Learning Tracker
- [ ] v7 — AI Chat Mentor
- [ ] v8 — Community
- [ ] v9 — Admin Dashboard

## Connecting real Firebase + Gemini

Two separate credential sets are needed — one for the browser (public, safe to
expose) and one for the backend (secret, never commit it).

**1. Frontend — `frontend/js/firebase-config.js`**
Firebase Console → your project → ⚙️ Project settings → General → "Your apps" →
Web app → SDK setup and configuration → copy the `firebaseConfig` object → paste
it in, replacing the `REPLACE_ME` placeholders.

**2. Backend — `backend/.env`**
Firebase Console → ⚙️ Project settings → Service accounts → Generate new private
key → downloads a JSON file. From that file, copy into `.env`:
- `project_id` → `FIREBASE_PROJECT_ID`
- `private_key` → `FIREBASE_PRIVATE_KEY` (keep the `\n` characters as-is, in quotes)
- `client_email` → `FIREBASE_CLIENT_EMAIL`

Then aistudio.google.com/apikey → Create API key → `GEMINI_API_KEY` in `.env`.

**3. Enable Auth providers**
Firebase Console → Authentication → Sign-in method → enable **Email/Password**
and **Google**.

**4. Run both halves locally**
```bash
# backend
cd backend && source venv/bin/activate && python3 app.py
# frontend (separate terminal)
cd frontend && python3 -m http.server 5500
```
Signup/login now create real Firebase users; profile saves to Firestore;
"Regenerate" on the roadmap page calls Gemini for real.

## Changelog

### Module 1 — 2026-07-06
- Repo scaffolding created.
- Landing page built with theme system (light/dark), hero signature (flight-path
  visual reflecting the "pilot" metaphor), process steps, feature grid, CTA.
- Flask skeleton with `/api/health` route and CORS configured.

### Module 1.1 — 2026-07-07 — Full frontend UI/UX pass
- Added `login.html`, `signup.html` — split-screen auth layout, client-side
  validation, password strength meter, Google button (placeholder — real
  wiring in Module 2).
- Added `profile.html` — full PRD field set (degree, college, year, country,
  dream career) plus chip-style tag inputs for interests/skills.
- Added `roadmap.html` — week-wise timeline with done/current/upcoming states,
  progress bar, resource links. Currently mock data.
- Added `dashboard.html` — readiness score, projects/certificates/streak stats,
  weekly activity chart (Chart.js), interactive goal checklist. Currently mock data.
- Added `css/components.css` — shared component library (cards, forms, chips,
  timeline, dashboard grid) built entirely on the tokens in `variables.css`, so
  the light/dark toggle works consistently across every page.
- **Nothing here is wired to Firebase or the backend yet** — every form/button
  either does client-side validation or shows a placeholder alert. That wiring
  is Module 2 (Auth) and Module 3 (Profile → Firestore).

### Module 2/3/4 — 2026-07-07 — Real connections wired
- `backend/auth.py` — Firebase Admin init + `require_auth` decorator verifying
  ID tokens on every protected route.
- `backend/database.py` — Firestore access layer (profile, roadmap, task progress).
- `backend/ai.py` — Gemini wrapper: `recommend_careers()`, `generate_roadmap()`,
  both requesting strict JSON with a safe fallback on parse failure.
- `backend/routes.py` — `/api/profile` (GET/POST), `/api/career/recommend`,
  `/api/roadmap/generate`, `/api/roadmap` (GET), `/api/roadmap/task`.
- `frontend/js/firebase-config.js` + `auth.js` — real Firebase Auth (email/password
  + Google), `apiFetch()` helper that auto-attaches the ID token, `requireAuth()`
  page guard.
- `login.html` / `signup.html` now call real Firebase Auth instead of alerts.
- `profile.html` now loads/saves via `/api/profile`.
- `dashboard.html` / `roadmap.html` have auth guards + logout; roadmap's
  "Regenerate" button calls the real Gemini endpoint. Dashboard stats and
  roadmap timeline **still render mock data** — wiring real numbers into those
  specific UI slots is the next small step once you've tested real responses.
- **Still needs from you:** your actual Firebase config object and `.env`
  values (see "Connecting real Firebase + Gemini" above) — nothing runs live
  until those are filled in.
