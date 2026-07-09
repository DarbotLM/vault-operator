# IMP-54-04a: new_task akzeptiert model_key (Sub-Agent auf konkretem Modell)

- **Status:** Done / Built
- **Prioritaet:** P2
- **Refs:** EPIC-26, FEAT-24-04, ADR-120
- **Source:** USER (GitHub Issue #54.4.1, Felipe Spengler)
- **Branch:** fix/issue-54
- **Datum:** 2026-07-09

## Problem

Der Nutzer moechte einem Sub-Agent (`new_task`) ein konkretes konfiguriertes Modell
mitgeben. Der Agent antwortete, das gehe nicht.

## Root Cause

Das `new_task`-Schema exponiert kein `model`-Property, und `execute` reichte keine
Overrides weiter ([NewTaskTool.ts](../../../src/core/tools/agent/NewTaskTool.ts)).
`SubtaskSpawnOverrides` trug nur `maxIterations` + `allowedTools`. Die einzige
Per-Child-Divergenz war `profile.tierOverride`; es gab keinen Pfad von einem
freien Modellnamen zu `childApi`.

## Fix

- `SubtaskSpawnOverrides.modelKey?: string` (Key "name|provider").
- `new_task`-Schema-Property `model_key` (optional, nicht required).
- Validierung in `NewTaskTool.execute` gegen `expandProviderConfigsToCustomModels`
  (Allowlist): unbekannter Key -> hilfreicher Fehler mit verfuegbaren Keys, kein
  stiller Fallback. `newTaskValidation` normalisiert nur den String.
- `spawnSubtask` ([AgentTask.ts](../../../src/core/AgentTask.ts)) loest `overrides.modelKey`
  gegen `providerConfigs` und baut `childApi = buildApiHandlerForModel(picked)`.
  Praezedenz: `overrides.modelKey` > `profile.tierOverride` > `parent.api`.

## Tests

`newTaskValidation.test.ts` (2 Cases: Normalisierung + Default). `NewTaskTool.test.ts`
(3 Cases: gueltiger Key -> overrides.modelKey durchgereicht; unbekannter Key -> Fehler,
kein Spawn; kein Key -> kein overrides.modelKey).

## Files

- `src/core/tools/types.ts`, `src/core/tools/agent/NewTaskTool.ts`,
  `src/core/tools/agent/newTaskValidation.ts`, `src/core/AgentTask.ts`

## Verwandt

Ueberschneidet sich mit dem Follow-up IMP-54-04c (Mode-Modell-Pin per Tier), das den
"Spezialist laeuft auf Modell X"-Fall alternativ ueber Modes abdeckt.
