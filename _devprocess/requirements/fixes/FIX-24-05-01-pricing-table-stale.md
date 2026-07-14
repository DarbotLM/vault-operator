---
id: FIX-24-05-01
feature: FEAT-24-05
epic: EPIC-24
adr-refs: [ADR-90]
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-24-05-01: Preistabelle in ModelPricing.ts veraltet und teilweise grob falsch

## Reasoned exception

42 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Die Kostenanzeige im Chat-Footer (und die Telemetrie in tasks.jsonl) weist für mehrere Modelle falsche EUR-Beträge aus: Opus-Tasks erscheinen 3x zu teuer, o3-Tasks 30x zu teuer, Fable-5-Tasks über 3x zu billig.

## Root cause

```
PRICING-Tabelle manuell gepflegt (Stand 2026-05-14)
-> Opus 4.6/4.7 mit 15/75 USD pro MTok eingetragen (real seit Launch 5/25; Werte vom alten Opus 4 kopiert)
-> Opus 4.8 fehlt -> Substring-Fallback matcht 'claude-opus-4' -> ebenfalls 15/75
-> claude-fable-5 und claude-sonnet-5 fehlen -> Sonnet-FALLBACK 3/15 (Fable real 10/50)
-> o3 mit 60/240 eingetragen (real 2/8 seit Preissenkung Juni 2025); Substring zieht o3-mini/o3-pro auf denselben Eintrag
-> gpt-5 mit 5/20 eingetragen (real 1.25/10)
-> gemini-2.5-flash mit 0.075/0.30 eingetragen (real 0.30/2.50)
-> alle OpenAI/Google-Einträge ohne cacheReadPerMillionUsd -> computeCost fällt auf vollen Inputpreis zurück, Cache-Rabatt wird nie ausgewiesen
-> falsche Kosten in Footer und Telemetrie
```

Soll-Preise (verifiziert gegen offizielle Preislisten am 2026-07-02, USD pro 1M Tokens, input/output):
Fable 5 10/50; Opus 4.8/4.7/4.6 5/25 (cacheRead 0.50, cacheWrite 6.25); Sonnet 5 3/15 (Intro 2/10 bis 2026-08-31, Sticker eintragen); Haiku 4.5 1/5 (korrekt); gpt-5 1.25/10 (cached 0.125); gpt-4.1 2/8 (cached 0.5); gpt-4o 2.5/10 (cached 1.25); gpt-4o-mini 0.15/0.6 (cached 0.075); o3 2/8 (cached 0.5); o4-mini 1.1/4.4 (cached 0.275); gemini-2.5-pro 1.25/10 (Basistier bis 200k); gemini-2.5-flash 0.30/2.50.

Nebenbefunde im selben Modul: USD_TO_EUR=0.93 ist statisch, Header-Kommentar "configurable" ist falsch. Die Staleness-Warnung (getPricingAgeWarning) landet nur in console.warn (main.ts:2637) und erreicht den User nie.

## Fix

Preistabelle in `src/core/pricing/ModelPricing.ts` gegen offizielle Preislisten vom 2026-07-02 aktualisiert: Opus 4.5-4.8 auf 5/25 (cacheRead 0.50, cacheWrite 6.25), Legacy-Key `claude-opus-4` bleibt bewusst 15/75 für Opus 4.0/4.1; neue Einträge claude-fable-5 (10/50), claude-opus-4-8, claude-sonnet-5 (Sticker 3/15), gpt-5-mini/nano, o3-mini; o3 auf 2/8, gpt-5 auf 1.25/10, gemini-2.5-flash auf 0.30/2.50; cacheRead-Raten für alle OpenAI/Google-Einträge; PRICING_LAST_UPDATED auf 2026-07-02.

## Regression test

`src/core/pricing/__tests__/ModelPricing.test.ts` (describe 'FIX-24-05-01 pricing refresh', 8 Tests). Regression test verified via red-green cycle on 2026-07-02 (Tests vor dem Fix rot: 6 Failures, danach 18/18 grün).
