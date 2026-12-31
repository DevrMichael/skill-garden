---
name: sg-audit-dependencies
description: Vurder avhengigheter for sårbarheter, utdaterte pakker, breaking changes og om en oppgradering er trygg. Bruk denne skillen når brukeren ser på en Renovate- eller Dependabot-PR, vurderer en major-oppgradering, eller vil vite om noe i avhengighetene haster.
---

# Audit Dependencies

Når du vurderer en oppgradering er målet et klart svar: merge, merge med forbehold, eller vent — og hvorfor.

## Workflow

### 1. Avgrens
- Gjelder det én PR, en sikkerhetssjekk av alt, eller en planlagt major-oppgradering?

### 2. Les hva som faktisk er endret
- Sjekk installert versjon mot ny versjon, og les changelog eller release notes for alle versjonene imellom
- Se etter breaking changes, deprecations og krav til peer dependencies

### 3. Sjekk hva det treffer hos oss
- Søk i kodebasen etter hvor pakken brukes
- En sårbarhet teller mest hvis vi faktisk bruker den sårbare delen
- Vurder om byggesteget, typene eller bundle-størrelsen påvirkes

### 4. Verifiser
- Installer oppgraderingen og kjør typecheck, tester og bygg før du anbefaler merge

### 5. Gi en anbefaling
- **Merge:** hvorfor det er trygt
- **Merge med forbehold:** hva som må testes eller overvåkes
- **Vent:** hva som er risikoen, og hva vi venter på

## Tone

Vær konkret. "Ser trygt ut" er ikke en vurdering — si hva du har sjekket og hva du ikke har sjekket.
