# FIX-44-39: Run-Scope-Grant speichert nur die grobe Effektklasse

> Status/Phase im BACKLOG. Epic: EPIC-44. Basis: ADR-153, FEAT-44-21 (Run-Scope).
> Befund: adversarialer Multi-Agent-Review 2026-07-14, CONFIRMED (P1).

## Problem

"Allow for this run" auf einer `call_plugin_api`-READ-Karte schaltet für den Rest des Runs
auch WRITE-Calls frei.

Kausalkette:

1. `toolEffects.ts:197` mappt `call_plugin_api` auf die EINE Effektklasse `plugin-api`.
   Ob ein Call liest oder schreibt, entscheidet erst der Input (FIX-44-03a,
   `isPluginApiWriteCall`).
2. `askOrDeny` speichert bei `rememberForRun` nur die grobe Effektklasse in
   `runApprovedEffects` (`ToolExecutionPipeline.ts:1027-1028`).
3. Der Run-Scope-Check (`ToolExecutionPipeline.ts:937-941`) liefert `auto`, BEVOR
   `isAutoApprovedBySettings` läuft, also bevor die read/write-Differenzierung
   (`pluginApiRead` vs. `pluginApiWrite`) überhaupt konsultiert wird.

Der permanente Pfad ("Always allow") löst dagegen korrekt per Input auf
(`effectToPermKey` + geteiltes `isPluginApiWriteCall`, FIX-44-03a). Nur der Run-Scope
war grob.

Nebenbefund S1: die Invariante "config/self-modify landen nie im Set" war nur ein
Kommentar. `askOrDeny` fügte den Effekt ohne `alwaysAsk`-Prüfung ein; sie hielt nur,
weil der Lookup-Pfad `alwaysAsk` VOR dem Set prüft. Das Set wird aber per Referenz mit
Subtasks geteilt, ein `config`-Eintrag darin ist ein latentes Leck.

## Fix

**Grant-Schlüssel statt Effektklasse.** Neuer Typ in `toolEffects.ts`:

```ts
export type ApprovalGrantKey = Exclude<ToolEffect, 'plugin-api'>
    | 'plugin-api:read' | 'plugin-api:write';
```

Die Pipeline löst input-abhängige Effekte beim Speichern UND beim Prüfen auf denselben
Schlüssel auf (`resolveGrantKey`): `plugin-api` wird via geteiltem `isPluginApiWriteCall`
zu `plugin-api:read` bzw. `plugin-api:write`, alle anderen Effekte behalten ihren
Klassen-Schlüssel. Ein Read-Grant deckt damit nie Writes.

**alwaysAsk-Guard beim Einfügen.** `askOrDeny` fügt nur noch ein, wenn
`!EFFECT_POLICY[effect].alwaysAsk`. Die Selbst-Eskalations-Sperre hängt damit nicht mehr
allein an der Prüfreihenfolge im Lookup.

`setRunApprovedEffects`/`getRunApprovedEffects` und `parentRunApprovedEffects`
(AgentTask) wechseln auf `Set<ApprovalGrantKey>`.

## Akzeptanzkriterien

- Run-Grant von einer plugin-api-READ-Karte: nächster READ-Call auto, nächster
  WRITE-Call fragt (und umgekehrt).
- Nach `rememberForRun` auf einer `config`/`self-modify`-Karte bleibt das Set leer
  (beobachtbar über `getRunApprovedEffects`).
- Bestehende runScopedApproval-Tests bleiben grün (plain Effekte unverändert).

## Key Files

- `src/core/tools/toolEffects.ts` (ApprovalGrantKey)
- `src/core/tool-execution/ToolExecutionPipeline.ts` (resolveGrantKey, Guard)
- `src/core/AgentTask.ts` (Typ parentRunApprovedEffects)
- `src/core/tool-execution/__tests__/runScopedApproval.test.ts` (Regression)
