# IMP-54-04b: configure_model list-Action + Reads auf providerConfigs

- **Status:** Done / Built
- **Prioritaet:** P2
- **Refs:** EPIC-26, FIX-26-99-03
- **Source:** USER (GitHub Issue #54.4, Felipe Spengler)
- **Branch:** fix/issue-54
- **Datum:** 2026-07-09

## Problem

Der Agent meldet, `activeModels` gebe `[]` zurueck, er koenne die konfigurierten
Modelle nicht sehen. Damit kann er auch kein Modell fuer new_task benennen.

## Root Cause

Die EPIC-26-Migration verschob den kanonischen Modell-Store von `settings.activeModels[]`
auf `settings.providerConfigs[]` und leert das Alt-Array. Das einzige agent-seitige
Modell-Tool `configure_model` liest ausschliesslich das geleerte `activeModels`
([ConfigureModelTool.ts](../../../src/core/tools/agent/ConfigureModelTool.ts)) und hat
keine `list`-Action -> der Agent sieht ein leeres Modell-Universum. Der FirstRunWizard
schreibt weiter ins Legacy-Array (die FIX-26-99-03-Falle).

## Fix

- Neue `list`-Action ueber `expandProviderConfigsToCustomModels(providerConfigs)`:
  zaehlt die konfigurierten Modelle auf (Key "name|provider" + displayName + provider),
  leere Liste -> hilfreicher Hinweis. Read-only, unkritisch.
- `select`/`test`-Reads von `activeModels` auf `providerConfigs` re-gepointed (behebt das
  falsche "none configured"; `test` funktioniert wieder gegen konfigurierte Modelle).

## Bekannte Grenze -> FIX-54-04d

`select` schreibt weiter `settings.activeModelKey`. `initApiHandler` bevorzugt aber
`getTierModel()` und konsultiert `activeModelKey` nie, wenn ein Tier-Modell existiert.
`select` hat damit fuer den laufenden Loop keinen Effekt. Ein wirksames `select` braucht
den Provider-/Tier-Pfad-Umbau (siehe FIX-54-04d). Der User-Wunsch (Sub-Agent auf Modell X)
wird durch IMP-54-04a abgedeckt, der Haupt-Loop bleibt ueber den Chat-Header steuerbar.

## Tests

`ConfigureModelTool.test.ts` (4 Cases): `list` zaehlt providerConfigs-Modelle auf; leere
providerConfigs -> Hinweis; `select` findet Modell in providerConfigs trotz leerem
activeModels; unbekannter Key -> Liste verfuegbarer Keys.

## Files

- `src/core/tools/agent/ConfigureModelTool.ts`
- NEU `src/core/tools/agent/__tests__/ConfigureModelTool.test.ts`
