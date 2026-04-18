# ravens-api

RavensEdge AI LLC — Vercel API backend

Serves BooksVersusMovies.com and future sites via site_id.

## Structure

api/          Vercel serverless functions
supabase/     SQL schema and migration scripts
scripts/      One-time migration and seed scripts
config/       Site configuration
docs/         Architecture and planning docs

## Setup

1. Copy .env.example to .env and fill in credentials
2. Run supabase/setup-phase1.sql in Supabase SQL editor
3. Run migration scripts to seed from existing JSON files
4. Deploy to Vercel

## Sites

site_id 1 = BooksVersusMovies.com
site_id 2 = TheApiaryGuide.com (future)
