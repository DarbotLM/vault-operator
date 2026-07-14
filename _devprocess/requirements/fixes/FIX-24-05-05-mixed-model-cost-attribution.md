---
id: FIX-24-05-05
feature: FEAT-24-05
epic: EPIC-24
adr-refs: [ADR-90, ADR-113, ADR-115]
plan-refs: [PLAN-43]
depends-on: [FIX-24-05-02]
created: 2026-07-02
---

# FIX-24-05-05: Summenbepreisung mischt Tokens verschiedener Modelle unter einer Modell-ID

## Reasoned exception

42 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Sobald ein Task Tokens mehrerer Modelle verbraucht (Advisor auf Flagship, Research-Subagents auf Fast-Tier, TaskRouter-Eskalation Helper zu Main mitten im Loop, Condensing auf dem Helper-Modell), ist der EUR-Betrag im Footer und in tasks.jsonl falsch: die Gesamtsumme aller Tokens wird mit genau einer Modell-ID bepreist.

## Root cause

```
AgentTask.run akkumuliert alle Tokens in vier modell-agnostische Totals
(totalInput/Output/CacheRead/CacheCreationTokens)
-> Subtask-Tokens (Advisor flagship, Research fast) landen in denselben Totals
-> TaskRouter-Eskalation wechselt this.api mitten im Loop; fruehe
   Helper-Iterationen werden am Ende mit der Main-Model-ID gemeldet
-> Condensing laeuft auf dem Helper-Modell, landet aber ununterscheidbar
   in den Totals (auxUsage)
-> onUsage meldet EINE modelId fuer die Gesamtsumme
-> TaskMonitor.onUsage und TaskTelemetry.record rufen computeCost(modelId,
   totals) mit dieser einen ID auf
-> Advisor-Flagship-Tokens werden z.B. zu Haiku- oder Sonnet-Raten
   ausgewiesen (bis Faktor 15 daneben, in beide Richtungen moeglich)
```

FIX-24-05-02 hat die Durchreichung der ID repariert; solange aber nicht pro Modell akkumuliert wird, bleibt die Bepreisung der SUMME strukturell falsch.

## Fix

Per-Modell-Akkumulation durch die gesamte Kette. `ModelPricing.ts` bekommt `ModelUsage`/`UsageByModel` plus die Helpers `addUsage`, `mergeUsageByModel` und `computeCostForBuckets` (Summe der per-Modell-computeCost). `AgentTask` führt ein Instanz-Feld `usageByModel` (Reset pro run): Hauptloop und Hard-Limit-Recovery attribuieren zur Chunk-Zeit an `this.api.getModel().id` (korrekt bei TaskRouter-Eskalation mitten im Loop), Condensing an `condensingModelId` (Helper-Modell), der FastPath-Planner meldet seine Modell-ID über den erweiterten onUsage-Callback, Subtask-Reports werden per `mergeUsageByModel` gemerged (Fallback: Attribution an die gemeldete Child-ID). Der onUsage-Callback trägt die Breakdown als 7. Parameter durch Sidebar und TaskMonitor; TaskMonitor und TaskTelemetry bepreisen mit `computeCostForBuckets`, sobald eine Breakdown vorliegt (Fallback: Single-ID wie bisher). tasks.jsonl persistiert `usageByModel`; die [Cost]-Debug-Zeile listet bei gemischten Tasks die beteiligten Modelle.

## Regression test

`src/core/pricing/__tests__/ModelPricing.test.ts` (describe 'FIX-24-05-05 per-model cost buckets', 5 Tests), `src/ui/sidebar/__tests__/TaskMonitor.test.ts` (describe 'per-model cost buckets', 3 Tests + aktualisierter Source-Pin), `src/core/__tests__/AgentTask.usageAccounting.test.ts` (Condense-Attribution), `src/core/telemetry/__tests__/TaskTelemetry.test.ts` (Summen-Kosten + Persistenz). Regression test verified via red-green cycle on 2026-07-02 (10 neue Tests vor dem Fix rot, danach alle grün).
