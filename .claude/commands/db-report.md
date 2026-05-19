# Generer mønsterrapport

Analyser community-databasen for nye deteksjonsmonster.

## Bruk pattern-analyst subagent til a:

1. Lese alle filer i database/channels/ og database/videos/
2. Sammenligne med naavaerende vekter i database/patterns/heuristics.json
3. Finne nye signalkorrellasjoner
4. Oppdatere heuristics.json
5. Skrive rapport til database/analysis/YYYY-MM-DD-rapport.md

## Kjor naar

- Ukentlig (automatisk via GitHub Actions)
- Naar databasen har vokst med 100+ nye oppforinger
- Naar falsk-positiv-raten ser hoy ut
