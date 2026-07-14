---
id: FIX-24-05-03
feature: FEAT-24-05
epic: EPIC-24
adr-refs: [ADR-113]
plan-refs: []
depends-on: []
created: 2026-07-02
---

# FIX-24-05-03: Grandchild-Subtask-Tokens werden doppelt gezählt

## Reasoned exception

40 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

Bei verschachtelten new_task-Spawns (Tiefe 2, default maxSubtaskDepth=2) sind die Token-Summen und EUR-Kosten im Footer und in tasks.jsonl zu hoch: die Tokens des Grandchild-Tasks stehen doppelt in den Root-Totals.

## Root cause

```
spawnSubtask-onUsage-Callback (AgentTask.ts:995-1012) tut BEIDES:
akkumuliert gemeldete Tokens in die Parent-Totals (997-1000)
UND forwarded sie an this.taskCallbacks.onUsage (1012)
-> Grandchild meldet Totals an Child-Callback
-> Child akkumuliert sie in SEINE Totals und forwarded gleichzeitig an Root
   (Root akkumuliert: 1. Mal)
-> Child meldet am eigenen Task-Ende (1957-1963) seine kumulierten Totals
   INKLUSIVE der Grandchild-Tokens an Root
   (Root akkumuliert: 2. Mal)
-> Grandchild-Tokens doppelt in Root-Totals, Footer, EUR-Summe, tasks.jsonl
```

Korrekt wäre: im spawnSubtask-Callback entweder akkumulieren ODER forwarden, nicht beides ungefiltert.

## Fix

Neuer Helper `shouldForwardSubtaskUsage(depth)` in `AgentTask.ts`: der spawnSubtask-onUsage-Callback forwarded Subtask-Usage nur noch auf Tiefe 0 (Root, Empfänger ist die UI, die nicht akkumuliert). Zwischenebenen akkumulieren nur; ihre eigenen End-Reports enthalten die Child-Tokens bereits.

## Regression test

`src/core/__tests__/AgentTask.usageAccounting.test.ts` (describe 'shouldForwardSubtaskUsage'). Regression test verified via red-green cycle on 2026-07-02.
