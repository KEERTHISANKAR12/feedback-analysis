# Signal — Customer Feedback Intelligence Platform

A full-stack platform that collects customer feedback, automatically classifies
sentiment and topics, surfaces recurring issues, and shows it all on an
analytics dashboard.

- **Backend**: FastAPI (Python) — REST API, JWT auth, per-business API keys
- **NLP**: VADER for sentiment (self-contained lexicon, no API cost, no network
  call at runtime) + TF-IDF/KMeans (scikit-learn) for automatic topic clustering
  and recurring-issue detection
- **Frontend**: React + Vite + Tailwind + Recharts
- **Database**: SQLite by default (zero setup) or Postgres (one env var)
- **Feedback collection**: REST API, a drop-in embeddable widget (`widget.js`,
  zero dependencies), or CSV import script

---

## 1. Run it locally (fastest way to see it working)

### Backend
```bash
cd backend
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python seed.py        # optional: populates demo data + prints demo login
uvicorn app.main:app --reload
```
API is now live at `http://localhost:8000` (docs at `http://localhost:8000/docs`).

### Frontend
```bash
cd frontend
npm install
echo "VITE_API_BASE=http://localhost:8000" > .env
npm run dev
```
Dashboard is now live at `http://localhost:5173`.

If you ran `seed.py`, log in with `demo@example.com` / `demo12345` to see a
populated dashboard immediately. Otherwise, sign up for a new account, grab
your API key from **Settings**, and POST some feedback in (curl snippet is
on that page) to see it flow through.

---

## 2. Run it with Docker (closest to production)

```bash
cp backend/.env.example backend/.env   # edit SECRET_KEY before going live
docker compose up --build
```
This starts Postgres, the FastAPI backend (port 8000), and an nginx-served
frontend build (port 5173) together. Good for a single VPS deployment too —
point a domain + reverse proxy (Caddy/nginx/Traefik) at it for HTTPS.

---

## 3. Deploy it live (free/cheap, no server management)

The fastest path to a real public URL: **Render** for the backend + Postgres,
**Vercel** for the frontend. Roughly 15 minutes.

### Step 1 — Push this project to a GitHub repo
```bash
git init
git add .
git commit -m "Initial commit"
# create a repo on GitHub, then:
git remote add origin <your-repo-url>
git push -u origin main
```

### Step 2 — Backend on Render
1. Go to [render.com](https://render.com) → **New → Web Service** → connect
   your repo → set **Root Directory** to `backend`.
2. Render auto-detects the Dockerfile, or set manually:
   - Build command: `pip install -r requirements.txt`
   - Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
3. Add a **PostgreSQL** instance (Render → New → PostgreSQL, free tier is
   fine to start) and copy its Internal Database URL.
4. Set environment variables on the web service:
   - `DATABASE_URL` = the Postgres URL from step 3
   - `SECRET_KEY` = output of `openssl rand -hex 32`
   - `CORS_ORIGINS` = your Vercel URL (set this after step 3, or use `*` to start)
5. Deploy. Note the resulting URL, e.g. `https://your-app.onrender.com`.

### Step 3 — Frontend on Vercel
1. Go to [vercel.com](https://vercel.com) → **New Project** → import the same
   repo → set **Root Directory** to `frontend`.
2. Framework preset: Vite. Add environment variable:
   - `VITE_API_BASE` = your Render backend URL from Step 2
3. Deploy. You'll get a URL like `https://your-app.vercel.app`.
4. Go back to Render and update `CORS_ORIGINS` to that Vercel URL, then
   redeploy the backend.

### Step 4 — Seed demo data (optional)
From your local machine, pointed at the live database:
```bash
cd backend
DATABASE_URL="<your Render Postgres URL>" python seed.py
```

You now have a live product: sign up, get an API key from Settings, and
either use the widget snippet or the REST API to start collecting real
feedback from your website or app.

**Alternative hosts** if you'd rather not use Render/Vercel: Railway or Fly.io
work the same way for the backend (Dockerfile-based); Netlify or Cloudflare
Pages work the same way for the frontend (static Vite build).

---

## How the NLP works (and why it's zero-cost)

- **Sentiment**: [VADER](https://github.com/cjhutto/vaderSentiment) is a
  rule-based lexicon tuned for short, informal text — reviews, tickets,
  social posts — which is exactly what customer feedback looks like. The
  lexicon ships inside the `vaderSentiment` pip package, so there's no
  external API call, no per-request cost, and no internet dependency at
  runtime.
- **Topics / recurring issues**: TF-IDF vectorizes each business's feedback,
  then KMeans clusters it into themes (pure scikit-learn, no pretrained
  model download). Clusters are re-computed in the background after each
  new submission. Clusters that skew negative and repeat often surface on
  the dashboard as "Recurring issues," with sample quotes and a rising/
  falling trend based on recent volume.
- **Per-item keywords**: a lightweight RAKE-style extractor pulls the top
  keyphrases from each individual feedback entry for quick scanning in the
  feedback list.

This keeps the whole thing runnable on a $7/mo instance with no API keys to
manage. If you outgrow it later, `app/nlp/sentiment.py` and
`app/nlp/topics.py` are the two files to swap in a transformer model or an
LLM API call — the rest of the app doesn't need to change.

---

## Project structure

```
backend/
  app/
    main.py            FastAPI app + CORS
    models.py           SQLAlchemy models (Business, Feedback)
    schemas.py           Pydantic request/response schemas
    security.py          Password hashing + JWT
    deps.py              Auth dependencies (JWT and API-key)
    services.py           Cluster recomputation
    nlp/
      sentiment.py        VADER sentiment analysis
      topics.py            TF-IDF/KMeans clustering + keyword extraction
    routers/
      auth.py              Signup / login / API key rotation
      feedback.py           Ingestion + listing
      analytics.py          Summary, trend, topics, recurring issues
  seed.py                Demo data generator
  requirements.txt
  Dockerfile

frontend/
  src/
    api.js               Axios client
    App.jsx               Routes
    pages/                Login, Signup, Dashboard, Feedback, Settings
    components/           Charts, tables, layout
  public/
    widget.js             Zero-dependency embeddable feedback form
  Dockerfile

docker-compose.yml      Postgres + backend + frontend, for local/VPS use
```

## Next steps worth considering as you grow
- Swap SQLite → Postgres before real traffic (one env var, see above)
- Move cluster recomputation to a proper job queue (Celery/RQ) once a
  single business passes tens of thousands of feedback items
- Add email digests ("your weekly recurring issues") — the data's already
  there in `/analytics/recurring-issues`
- Add role-based multi-user accounts per business if you need team seats
