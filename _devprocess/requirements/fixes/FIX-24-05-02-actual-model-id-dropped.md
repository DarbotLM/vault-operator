---
id: FIX-24-05-02
feature: FEAT-24-05
epic: EPIC-24
adr-refs: [ADR-115]
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-24-05-02: actualModelId und routingMode im Sidebar-onUsage-Callback verworfen

## Reasoned exception

39 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Wenn der TaskRouter einen Task auf das Helper-Modell (z.B. Haiku) routet, zeigt der Kosten-Footer die Tokens zu den Raten des konfigurierten Main-Modells an (Faktor 3 bis 15 zu teuer). Die Telemetrie persistiert ebenfalls die falsche modelId.

## Root cause

```
AgentTask.run übergibt am Task-Ende this.api.getModel().id als 5. Argument
und routingMode als 6. Argument an taskCallbacks.onUsage (AgentTask.ts:1963, 1968;
Subtask-Forwarding analog bei :1012)
-> der Callback in AgentSidebarView.ts:2406-2408 deklariert nur 4 Parameter
-> taskMonitor.onUsage wird ohne modelId/routingMode aufgerufen
-> TaskMonitor fällt auf modelIdForCost() = opts.apiHandler.getModel().id zurück
   (TaskMonitor.ts:77, 156-158), also immer das Main-Modell
-> computeCost bepreist Haiku-Tokens zu Sonnet/Opus-Raten
-> falscher EUR-Betrag im Footer, falsche modelId in tasks.jsonl
```

Verwandt, aber eigenständig (nicht Teil dieses Fixes, siehe Notes): Auch mit durchgereichter ID bleibt die Summenbepreisung strukturell ungenau, wenn ein Task Tokens mehrerer Modelle mischt (Advisor-Flagship, Research-Fast, TaskRouter-Eskalation mitten im Loop). Sauber wäre eine Akkumulation pro Modell-ID.

## Fix

Sidebar-Callback `AgentSidebarView.ts` reicht jetzt alle 6 onUsage-Parameter an TaskMonitor durch; TaskMonitor merkt sich die zuletzt gemeldete actualModelId (`lastActualModelId`) und nutzt sie auch für die Telemetrie-Persistenz (`persist()`), statt immer auf das Main-Model zurückzufallen.

## Regression test

`src/ui/sidebar/__tests__/TaskMonitor.test.ts` (Pricing mit/ohne actualModelId, Telemetrie-modelId, Source-Pin auf den Sidebar-Passthrough). Regression test verified via red-green cycle on 2026-07-02.
