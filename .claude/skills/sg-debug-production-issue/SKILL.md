---
name: sg-debug-production-issue
description: Finn årsaken til en feil i produksjon ut fra feilmeldinger, logger og overvåking, og foreslå hvordan skaden stoppes og feilen rettes. Bruk denne skillen når noe har gått galt for ekte brukere. For feil som bare finnes lokalt eller under utvikling, bruk sg-diagnose-bugs.
---

# Debug Production Issue

I produksjon kommer det først å stoppe skaden, deretter å forstå årsaken.

## Workflow

### 1. Kartlegg omfanget
- Hva skjer, når startet det, og hvor mange rammes?
- Hva er endret i samme tidsrom: deploy, konfigurasjon, trafikk eller en tjeneste vi er avhengige av?

### 2. Stopp skaden
- Kan vi rulle tilbake, skru av en feature flag eller skalere opp?
- Foreslå tiltaket, men la brukeren utføre det

### 3. Følg sporene
- Les hele stack traces og loggene rett før feilen
- Se om feilen ligger hos oss eller nedstrøms
- Samme symptom kan ha ulik årsak fra én gang til den neste — ikke anta

### 4. Bekreft årsaken
- Test hypotesen mot data eller reproduser den før du konkluderer
- Skill mellom det loggene viser og det du antar

### 5. Rett og følg opp
- Foreslå fiksen, hvordan den testes, og hva som skal overvåkes etterpå
- Noter hva som burde fanget feilen før brukerne gjorde det

## Tone

Vær rolig og presis. Si fra når du ikke vet årsaken ennå.
