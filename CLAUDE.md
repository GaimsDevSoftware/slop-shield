# Slop Shield

Safari extension for Mac som oppdager og filtrerer AI-generert
innhold på YouTube. Bygget med Safari Web Extension (JavaScript)
med en SwiftUI-wrapper for Mac App Store.

## Arkitektur

Monorepo med fire komponenter:
- `extension/` — Safari Web Extension (JavaScript/TypeScript)
- `backend/`   — API-server (TypeScript + Hono + Bun)
- `database/`  — Åpen JSON-database (GitHub, MIT-lisens)
- `pipeline/`  — GitHub Actions / AI-mønstersanalyse

## Kjerneprinsipper

1. PRIVACY FIRST — ingen data forlater enheten uten eksplisitt
   bruker-opt-in. UUID genereres på klientsiden, aldri server.
2. LOKAL ANALYSE FØRST — heuristikk og Web Audio API DSP kjøres
   lokalt. API-kall er siste utvei og alltid opt-in.
3. ÅPN DATABASE — database/channels/ og database/videos/ er åpen
   kildekode. Alle kan bygge på den.
4. LAV TERSKEL PERSONLIG, HØY FOR COMMUNITY — brukerens egne
   blokk er øyeblikkelig lokalt. Community-databasen krever
   minimum 15 bekreftede flagg + AI-valideringspass.

## Tech Stack

- Extension:  JavaScript/TypeScript, Web Audio API, Safari WebExtension APIs
- Wrapper:    SwiftUI (Mac App Store distribusjon)
- Backend:    TypeScript, Hono, Bun, Postgres
- Hosting:    Railway
- Database:   JSON-filer på GitHub, synkronisert nattlig
- Pipeline:   GitHub Actions + Claude API (claude-sonnet-4-20250514)

## Prosjektstruktur

extension/src/
  content/     — content scripts (YouTube DOM-manipulasjon)
  audio/       — Web Audio API DSP-analyse
  heuristics/  — tekstbasert slop-detektion
backend/src/   — Hono API-ruter og DB-logikk
database/
  channels/    — bekreftede AI-kanaler (JSON per kanal)
  videos/      — bekreftede AI-videoer (JSON per video)
  patterns/    — heuristics.json (vekter og terskler)
  analysis/    — ukentlige AI-mønstersrapporter
pipeline/      — GitHub Actions workflows

## Vanlige kommandoer

# Extension (kjør fra extension/)
bun run dev          # watch-modus
bun run build        # produksjonsbygg
bun run test         # kjør tester

# Backend (kjør fra backend/)
bun run dev          # dev-server med hot reload
bun run test         # Vitest
bun run db:migrate   # kjør migrasjoner

# Database-validering (kjør fra database/)
bun run validate     # JSON Schema-validering
bun run stats        # vis statistikk

# Xcode (kjør fra rot)
xcodebuild -scheme SlopShield -destination "platform=macOS" build
xcodebuild -scheme SlopShield -destination "platform=macOS" test

## Kritiske sikkerhetsregler

- Aldri logg video-ID eller kanal-ID knyttet til bruker-UUID
- All UUID-generering skjer på klientsiden
- Thumbnail-analyse er opt-in, aldri default
- Terskel for homepage-filtrering: 15+ flagg + AI-validering
- Aldri commit API-nøkler eller hemmeligheter

## Deteksjonssignaler (prioritert rekkefølge)

1. YouTube C2PA/AI-disclosure labels  (gratis, høyest nøyaktighet)
2. Crowdsourced kanal-database        (vokser over tid)
3. Lokal audio DSP via Web Audio API  (pitch, cadence, energi)
4. Transcript heuristikk              (SlopDetector-metodikk)
5. Tittel/beskrivelse patterns        (rask første-filter)
6. Kanaldata: upload-frekvens         (korroborering)
7. Thumbnail vision API               (opt-in, siste utvei)
