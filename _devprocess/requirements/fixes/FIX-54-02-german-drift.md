# FIX-54-02: Agent driftet unaufgefordert ins Deutsche

- **Status:** Done / Built
- **Prioritaet:** P2
- **Refs:** EPIC-42, FIX-42-01-02
- **Source:** BUG (GitHub Issue #54.2, Felipe Spengler)
- **Branch:** fix/issue-54
- **Datum:** 2026-07-09

## Problem

Auf ein englisches "Hi" antwortet das Modell (Qwen3.6-35B ueber NeuralWatt, ein
OpenAI-kompatibler Provider) auf Deutsch ("Hey! Was kann ich fuer dich tun?") und
haengt weiter deutsche Saetze an, obwohl keine deutsche Praeferenz gesetzt ist.

## Root Cause

Die naheliegende Hypothese (VO lokalisiert den System-Prompt auf die Obsidian-UI-Sprache)
ist **widerlegt**: `buildSystemPromptForMode` baut den Prompt aus rein englischen
Section-Funktionen, kein `t()`/`getActiveLocale()` in `src/core/prompts/`. Der
Onboarding-Pfad (die einzige locale-abhaengige Einspeisung) ist aus, sobald ein
Provider konfiguriert ist.

Zwei reale, locale-unabhaengige VO-Beitraege:

1. **Deutsche Beispiel-Tokens im immer gesendeten Prompt.** [responseFormat.ts](../../../src/core/prompts/sections/responseFormat.ts)
   hardcodete `"Antwort:"`, `"## Neuronale Netze"`, `"## Anwendungsbereiche"`,
   `"Kurz:"`, `"Zusammenfassung:"`. Das ist das einzige Deutsch, das JEDES Modell
   erreicht, unabhaengig von der UI-Sprache.
2. **Keine Direktive fuer die Antwortsprache.** Die einzigen Sprach-Anweisungen galten
   nur fuer den Followups-Block, nicht fuer den Antwortkoerper. Ein schwaches 35B-Modell
   bekam null Fuehrung und driftete bei "Hi" ins Deutsche.

## Fix

- Deutsche Beispiel-Tokens neutralisiert (`Answer:`, `## Neural Networks`,
  `## Applications`; deutsche Forbidden-Prefixes entfernt).
- Neue Top-Level-Direktive: "Respond in the same language the user writes in. If the
  language is unclear or on the very first message, default to English. Never switch
  languages unprompted."

Mitigation, keine Garantie: Restdrift eines 35B-Modells ist modellseitig (VO-fremd).
Separater, code-seitig nicht ausschliessbarer Pfad: deutsch verfasste Custom-Instructions
oder Memory/Soul-Fakten werden verbatim durchgereicht.

## Tests

`responseFormat.test.ts` (2 Cases): keine deutschen Tokens mehr + Sprach-Direktive
vorhanden. Kein bestehender Test assertete auf die deutschen Tokens (verifiziert).

## Files

- `src/core/prompts/sections/responseFormat.ts`
- NEU `src/core/prompts/sections/__tests__/responseFormat.test.ts`
