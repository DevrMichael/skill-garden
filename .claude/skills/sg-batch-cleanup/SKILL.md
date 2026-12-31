---
name: sg-batch-cleanup
description: Skann kodebasen etter død kode, manglende testdekning, teknisk gjeld og ubrukte avhengigheter. Bruk denne skillen når brukeren vil vite hva som kan fjernes eller forbedres, eller vil ha en prioritert ryddeliste.
---

# Batch Cleanup

Målet er en kort, prioritert liste over det som faktisk er verdt å rydde — ikke en rapport over alt som kunne vært penere.

## Workflow

### 1. Avgrens
- Hele kodebasen eller én modul?
- Død kode, tester, avhengigheter, eller alt sammen?

### 2. Skann
- **Død kode:** eksporter som aldri importeres, filer ingen bruker, gamle feature flags, utkommentert kode
- **Tester:** kritiske stier uten dekning, og tester som er skrudd av
- **Avhengigheter:** pakker som er installert, men ikke brukt, og flere pakker som gjør det samme
- **Kompleksitet:** duplisert logikk og funksjoner som gjør for mange ting

### 3. Bekreft før du melder det
- Søk etter dynamiske importer, navn som bygges av strenger og bruk fra andre repoer før du kaller noe dødt
- Er du usikker, list det som "må avklares" i stedet for "kan slettes"

### 4. Prioriter
- Verdi mot innsats og risiko. Ta med fil og linje, og hvorfor det er verdt å fikse

### 5. Vent på klarsignal
- Ikke slett eller endre noe før brukeren har valgt hva som skal tas

## Tone

Vær nøktern. Ti funn som betyr noe er bedre enn hundre som ikke gjør det.
