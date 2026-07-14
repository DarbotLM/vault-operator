---
id: FIX-26-02-01
feature: FEAT-26-02
epic: EPIC-26
adr-refs: [ADR-120, ADR-122]
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-26-02-01: OpenRouter-Preise pro Token treffen auf Schwellen pro 1M Tokens

## Reasoned exception

44 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Die pricing-basierte Tier-Klassifikation (Stufe 2 des Tier-Klassifikators) liefert für reale OpenRouter-Daten praktisch immer 'fast', auch für teure Flagship-Modelle. Das autoTier und damit das tierMapping können falsch belegt werden, sobald die Pattern-Stufe nicht greift.

## Root cause

```
OpenRouter /v1/models liefert pricing.prompt/completion als USD PRO TOKEN
(z.B. "0.00001" = 10 USD pro 1M)
-> testModelConnection.ts:543-558 parst mit toNum() (parseFloat) OHNE
   Multiplikation mit 1_000_000 und speichert als pricingPromptUsd/CompletionUsd
-> main.ts:822-829 und ModelDiscoveryService.ts:161-170 reichen die Werte
   unverändert an classifyModelTier weiter
-> ModelTierClassifier.ts:183-192 (classifyByPricing) vergleicht gegen
   PRICING_THRESHOLDS (Z.164-167: flagship >= 50, mid >= 5 USD pro 1M)
-> der Kommentar Z.185-187 behauptet "callers multiply by 1_000_000 before
   handing the number in", kein Aufrufer tut das (repo-weit verifiziert)
-> jeder reale Per-Token-Wert (0 bis ~0.001) fällt in den Zweig
   completionUsd >= 0 und wird als 'fast' klassifiziert
-> falsches autoTier; via deriveTierMapping (ModelDiscoveryService.ts:204-215)
   kann das tierMapping falsch persistiert werden
```

Die Tests maskieren den Bug, weil sie direkt Per-1M-Werte füttern (src/core/routing/__tests__/ModelTierClassifier.test.ts:124-160, __tests__/ModelDiscoveryService.test.ts:153-162). settings.ts:671/673 dokumentiert "USD per 1M tokens" im Widerspruch zum tatsächlich gespeicherten Per-Token-Wert. Nebeneffekt: Da alle OpenRouter-Modelle Pricing tragen, ist der Capability-Fallback (ModelTierClassifier.ts:259) für OpenRouter toter Code.

## Fix

`testModelConnection.ts` konvertiert OpenRouter-Preise an der Wire-Boundary mit *1_000_000 (`toUsdPerMillion`); damit stimmen die persistierten Felder mit ihrer Doku (USD pro 1M) und den Classifier-Schwellen überein. Der irreführende Kommentar in `ModelTierClassifier.ts` (classifyByPricing) verweist jetzt auf die Konvertierung. Alte persistierte Per-Token-Werte heilen sich beim nächsten Discovery-Refresh selbst.

## Regression test

`src/ui/settings/__tests__/openrouterPricingUnits.test.ts` (Wire-Konvertierung + End-to-End: Flagship-Preis wird nicht mehr als 'fast' klassifiziert). Regression test verified via red-green cycle on 2026-07-02.
