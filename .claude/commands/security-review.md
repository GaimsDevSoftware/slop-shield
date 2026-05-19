# Sikkerhetsgjennomgang

Kjor fullstendig sikkerhetsgjennomgang for release.

## Bruk security-reviewer subagent pa:

1. extension/src/        - privacy og data-lekkasje
2. backend/src/          - API-eksponering og rate limiting
3. database/             - injeksjonsrisiko i JSON-struktur
4. .github/workflows/    - pipeline-sikkerhet

## Output

Generer rapport i docs/security-YYYY-MM-DD.md med:
- Funn rangert etter alvorlighetsgrad
- Konkrete linjereferanser
- Forslag til fix
- Samlet risikovurdering: Lav / Middels / Hoy
