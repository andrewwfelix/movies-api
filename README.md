[//]: # (Destination: README.md)
[//]: # (Format: BooksVersusMovies standard markdown v1)

# ravens-api

RavensEdge AI LLC — Vercel API backend

Serves BooksVersusMovies.com (site_id=1) and future sites via site_id.
Static sites stay on their own repos. This repo adds the API and persistence layer.

---

## Architecture

```
Static site (movies repo, Netlify)
    ↓ reads from
ravens-api (Vercel)
    ↓ reads/writes
Supabase (Postgres)
    ↑ seeded from
Migration scripts (run once)
```

The static site dashboard fetches from /api/* endpoints.
If the API is unavailable, the dashboard falls back to cached JSON files.
The live review pages are never affected by this repo.

---

## Project Structure

```
ravens-api/
  api/
    gsc.js              GET — fetch GSC data, write to analytics_history, return Tab 1 data
    analytics.js        GET — fetch GA4 session data
    tasks.js            GET/PATCH — read and update tasks
    docs.js             GET — decisions, notes, brainstorming
    docs-sync.js        POST — parse markdown files, upsert to Supabase (cron weekly)
    config.js           GET/PATCH — site config key-value store (Phase 1.5)
  supabase/
    setup-phase1.sql    Complete Phase 1 schema — run once in Supabase SQL editor
  scripts/
    migrate/
      seed-analytics.js   dashboard-data/gsc-24-hour.json → analytics_history
      seed-tasks.js        dashboard-data/project-status.json → tasks
      seed-decisions.js    dashboard-data/decisions.json → decisions
      seed-notes.js        dashboard-data/notes.json → notes
      seed-brainstorming.js dashboard-data/brainstorming.json → brainstorming
  config/
    sites.json            Site registry — site_id, name, URL, affiliate ID
  docs/
    README.md             This file
    architecture.md       Detailed architecture decisions
  .env.example            Environment variable template
  vercel.json             Vercel function config + cron schedule
  package.json
```

---

## Sites

| site_id | Site | Status |
|---------|------|--------|
| 1 | BooksVersusMovies.com | Active |
| 2 | TheApiaryGuide.com | Future |

---

## Environment Variables

Copy `.env.example` to `.env` and fill in all values before running locally.
All variables must also be set in Vercel project settings before deploying.

```
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_KEY=        # server only — never expose to browser
GOOGLE_CLIENT_EMAIL=         # from Google Cloud service account JSON
GOOGLE_PRIVATE_KEY=          # full private key including BEGIN/END markers
GSC_SITE_URL=https://booksversusmovies.com/
GA_PROPERTY_ID=              # numeric GA4 property ID
BEEHIIV_API_KEY=
BEEHIIV_PUBLICATION_ID=
OPENROUTER_API_KEY=
SITE_ID=1
```

---

## Setup (in order)

1. Google Cloud service account (covers both GSC and GA4)
   - Create project at console.cloud.google.com
   - Enable: Google Search Console API, Google Analytics Data API
   - Create service account, download JSON credentials
   - Add service account email to GSC property (Full permission)
   - Add service account email to GA4 property (Viewer)

2. Supabase project
   - Create project at supabase.com
   - Run supabase/setup-phase1.sql in SQL editor
   - Copy URL, anon key, service_role key to .env

3. Vercel project
   - Import this repo at vercel.com
   - Add all environment variables from .env
   - Deploy

4. Seed Supabase
   - Run migration scripts from scripts/migrate/ in order
   - Verify data appears in Supabase table editor

5. Wire dashboard
   - Update fetch paths in movies repo dashboard HTML
   - Verify each tab loads from API before removing JSON fallbacks

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/gsc | GSC data last 14 days, writes to analytics_history |
| GET | /api/analytics | GA4 session data |
| GET | /api/tasks | Tasks from Supabase, grouped by section |
| PATCH | /api/tasks/:id | Update task status |
| GET | /api/docs | decisions, notes, or brainstorming (?type=) |
| POST | /api/docs-sync | Parse markdown files, upsert to Supabase |
| GET | /api/config | All site config key-value pairs |
| PATCH | /api/config | Update a config key |

---

## Crons (vercel.json)

| Schedule | Endpoint | Purpose |
|----------|----------|---------|
| 0 6 * * * | /api/gsc | Daily GSC refresh at 6am |
| 0 7 * * 1 | /api/docs-sync | Weekly markdown sync on Mondays |

---

## Supabase Schema (Phase 1 tables)

- analytics_history — daily GSC snapshots per site
- tasks — project tasks and daily checklist items
- decisions — architectural and product decision log
- notes — general notes and structured ideas
- brainstorming — LLM brainstorming sessions and feedback log

Full schema with indexes, RLS policies, and triggers: supabase/setup-phase1.sql

Phase 1.5 addition (post Phase 1 stable):
- site_config — key-value store for dashboard-editable config (nav, featured slugs, tagline)

---

## What This Is Not

This repo does not contain:
- Review content or HTML pages (those live in the movies repo)
- The content generation pipeline (pipeline-spotlight.js etc. stay in movies repo)
- The static site CSS or templates

Phase 2 (future): Content pipeline moves here as Vercel functions.
Phase 2 is a separate planning document.

---

## Related Repos

- movies — BooksVersusMovies.com static site and content pipeline
- (future) apiary — TheApiaryGuide.com static site

---

RavensEdge AI LLC
