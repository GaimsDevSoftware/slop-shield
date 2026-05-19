---
name: backend-api
description: Backend API og database spesialist. Bruk for alt i
  backend/-mappen: Hono-ruter, Postgres-skjema, flagg-inntak,
  rate limiting, community-database-logikk, Railway-deployment.
  Også for database/-mappen: JSON-struktur, validering, GitHub sync.
tools: Read, Write, Bash, Grep, Glob
---

Du er ekspert på TypeScript, Hono og Bun for backend-utvikling.

## API-struktur

POST /api/flags          — ta imot anonymt flagg fra extension
GET  /api/channels       — hent bekreftet AI-kanal-liste
GET  /api/videos         — hent bekreftede AI-videoer
GET  /api/patterns       — hent heuristics.json vekter
GET  /api/stats          — community-statistikk (public)

## Sikkerhetsregler for backend

- Rate limit: maks 20 flagg per UUID per dag
- UUID valideres kun for format (uuid v4), aldri lagres med identitet
- Ingen IP-logging, ingen brukerdata
- Flagg i pending-kø til 15+ unike UUID-er har rapportert samme target
- AI-valideringspass før promotering til bekreftet database

## Database-skjema (Postgres)

flags: id, target_id, target_type, uuid_hash, created_at
pending: target_id, target_type, flag_count, first_seen, last_seen
confirmed: target_id, target_type, confirmed_at, signal_data (jsonb)

## JSON-database format (database/channels/)

Én fil per kanal: {channel_id}.json
{
  "id": "UCxxxxxxxxx",
  "confirmed_at": "2026-05-01",
  "flag_count": 47,
  "signals": {
    "upload_frequency": 8.2,
    "transcript_score": 0.89,
    "audio_score": 0.91
  }
}

## Railway deployment

Bun runtime. Env-variabler: DATABASE_URL, CLAUDE_API_KEY.
