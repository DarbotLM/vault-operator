---
id: FIX-24-05-04
feature: FEAT-24-05
epic: EPIC-24
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-24-05-04: Condensing- und FastPath-LLM-Calls verwerfen ihre usage-Chunks

## Symptom

Die im Footer und in der Telemetrie ausgewiesenen Token-Zahlen und Kosten sind zu niedrig: LLM-Calls für Context-Condensing und den FastPath tauchen nirgends auf, obwohl sie real Tokens verbrauchen.

## Root cause

```
condenseHistory konsumiert vom Provider-Stream nur 'text'-Chunks
(AgentTask.ts:2473-2480)
-> der 'usage'-Chunk am Stream-Ende wird verworfen
-> totalInput/OutputTokens (run()-Locals, AgentTask.ts:895-898) werden nur im
   Hauptloop (1513-1518) und im Hard-Limit-Recovery (1940-1945) akkumuliert
-> Condensing-/FastPath-Tokens fehlen in onUsage und onTaskTelemetry
-> Footer und tasks.jsonl weisen zu niedrige Tokens und Kosten aus
```

## Fix

Neues Instanz-Feld `auxUsage` in `AgentTask.ts`: der Condensing-Stream akkumuliert usage-Chunks dort hinein; `FastPathExecutor` bekommt einen optionalen onUsage-Konstruktor-Callback, den AgentTask mit einer auxUsage-Closure belegt. `drainAuxUsage()` merged die Werte an allen drei Report-Sites (Success-onUsage/Telemetrie, Abort-Telemetrie, Error-Telemetrie) in die Task-Totals.

## Regression test

`src/core/__tests__/AgentTask.usageAccounting.test.ts` (describe 'condenseHistory usage accounting'). Regression test verified via red-green cycle on 2026-07-02.
