# Legg til nytt deteksjonssignal

Følg disse stegene for å legge til et nytt signal i deteksjonssystemet.

## Steg

1. Definer signalet i `extension/src/heuristics/` eller `extension/src/audio/`
   - Gi det en klar score-funksjon som returnerer 0.0-1.0
   - Skriv enhetstester i `extension/tests/`

2. Registrer signalet i `extension/src/content/scorer.js`
   - Legg til vekt i signal-vekt-kartet
   - Definer terskel for når signalet er "sterkt"

3. Legg til startvekt i `database/patterns/heuristics.json`
   - Start konservativt (lav vekt) til vi har data
   - Dokumenter hva signalet måler

4. Oppdater CLAUDE.md-listen over deteksjonssignaler

5. Bygg og test:
   ```
   cd extension && bun run test
   ```

6. Dokumenter i `docs/signals.md`
