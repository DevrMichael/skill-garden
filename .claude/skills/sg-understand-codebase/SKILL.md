---
name: sg-understand-codebase
description: Kartlegg arkitektur, hovedmoduler, dataflyt og innganger i en kodebase. Bruk denne skillen når brukeren er ny i et repo, skal endre en ukjent del, eller trenger en oversikt over hvordan noe henger sammen.
---

# Understand Codebase

Målet er at brukeren vet hvor en endring hører hjemme og hva den kan ødelegge.

## Workflow

### 1. Avgrens
- Oversikt over hele systemet, eller hvordan én funksjon virker fra start til slutt?

### 2. Finn inngangene
- Oppstartsfiler, ruter, API-endepunkter, jobber og konfigurasjon

### 3. Følg dataen
- Hvor kommer den inn, hva skjer med den, hvor lagres den, og hvor går den ut?
- Les koden, ikke bare dokumentasjonen — den kan være utdatert

### 4. Noter det som ikke er opplagt
- Mønstre som går igjen, antakelser koden bygger på, og fallgruver

### 5. Presenter
- To–tre setninger om hva systemet gjør
- Delene og hvordan de henger sammen
- Nøkkelfilene, med hva de gjør
- Hvordan det bygges og testes
- Hva du ikke har undersøkt

## Tone

Vær kort. Pek til filer og linjer i stedet for å gjengi koden.
