# Deteksjonssignaler

Oversikt over alle signaler Slop Shield bruker for aa detektere AI-generert innhold.

## Signalrekkefølge (prioritert)

### 1. YouTube C2PA / AI-disclosure labels
- Kilde: YouTube DOM
- Kostnad: Gratis, ingen API-kall
- Noyaktighet: ~100% naar tilstede
- Dekning: Lav (frivillig, men vokser)

### 2. Community-database (crowdsourced)
- Kilde: Bekreftede kanaler/videoer fra community
- Kostnad: Gratis, cachet lokalt
- Noyaktighet: ~95% for kjente kanaler
- Dekning: Vokser med antall brukere

### 3. Audio DSP via Web Audio API
- Kilde: Lokal analyse av lydstrom
- Kostnad: Gratis, kjoerer lokalt
- Signaler: pitch variance, energy flatness, cadence
- Noyaktighet: ~70-78% alene
- Trigger: 15 sekunder inn i avspilling

### 4. Transcript-heuristikk
- Kilde: YouTube timedtext API
- Kostnad: Gratis, lokal analyse
- Metode: SlopDetector-metodikk (300+ flaggede ord)
- Noyaktighet: ~70-75% alene

### 5. Tittel / beskrivelse patterns
- Kilde: YouTube DOM
- Kostnad: Gratis, instant
- Bruk: Rask foerste-filter

### 6. Kanal upload-frekvens
- Kilde: Kanal-metadata fra DOM
- Kostnad: Gratis
- Terskel: >4 videoer/dag er mistenkt

### 7. Thumbnail vision API (opt-in)
- Kilde: Ekstern API (Claude Vision / Hive)
- Kostnad: ~0.001-0.003 USD per analyse
- Bruk: Kun paa eksplisitt bruker-forespørsel
