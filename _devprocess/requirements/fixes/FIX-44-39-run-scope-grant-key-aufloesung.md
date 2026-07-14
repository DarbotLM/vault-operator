# FIX-44-39: Run-Scope-Grant speichert nur die grobe Effektklasse

> Status/Phase im BACKLOG. Epic: EPIC-44. Basis: ADR-153, FEAT-44-21 (Run-Scope).
> Befund: adversarialer Multi-Agent-Review 2026-07-14, CONFIRMED (P1).

## Problem

"Allow for this run" auf einer `call_plugin_api`-READ-Karte schaltet fuer den Rest des Runs
auch WRITE-Calls frei.

Kausalkette:

1. `toolEffects.ts:197` mappt `call_plugin_api` auf die EINE Effektklasse `plugin-api`.
   Ob ein Call liest oder schreibt, entscheidet erst der Input (FIX-44-03a,
   `isPluginApiWriteCall`).
2. `askOrDeny` speichert bei `rememberForRun` nur die grobe Effektklasse in
   `runApprovedEffects` (`ToolExecutionPipeline.ts:1027-1028`).
3. Der Run-Scope-Check (`ToolExecutionPipeline.ts:937-941`) liefert `auto`, BEVOR
   `isAutoApprovedBySettings` laeuft, also bevor die read/write-Differenzierung
   (`pluginApiRead` vs. `pluginApiWrite`) ueberhaupt konsultiert wird.

Der permanente Pfad ("Always allow") loest dagegen korrekt per Input auf
(`effectToPermKey` + geteiltes `isPluginApiWriteCall`, FIX-44-03a). Nur der Run-Scope
war grob.

Nebenbefund S1: die Invariante "config/self-modify landen nie im Set" war nur ein
Kommentar. `askOrDeny` fuegte den Effekt ohne `alwaysAsk`-Pruefung ein; sie hielt nur,
weil der Lookup-Pfad `alwaysAsk` VOR dem Set prueft. Das Set wird aber per Referenz mit
Subtasks geteilt, ein `config`-Eintrag darin ist ein latentes Leck.

## Fix

**Grant-Schluessel statt Effektklasse.** Neuer Typ in `toolEffects.ts`:

```ts
export type ApprovalGrantKey = Exclude<ToolEffect, 'plugin-api'>
    | 'plugin-api:read' | 'plugin-api:write';
```

Die Pipeline loest input-abhaengige Effekte beim Speichern UND beim Pruefen auf denselben
Schluessel auf (`resolveGrantKey`): `plugin-api` wird via geteiltem `isPluginApiWriteCall`
zu `plugin-api:read` bzw. `plugin-api:write`, alle anderen Effekte behalten ihren
Klassen-Schluessel. Ein Read-Grant deckt damit nie Writes.

**alwaysAsk-Guard beim Einfuegen.** `askOrDeny` fuegt nur noch ein, wenn
`!EFFECT_POLICY[effect].alwaysAsk`. Die Selbst-Eskalations-Sperre haengt damit nicht mehr
allein an der Pruefreihenfolge im Lookup.

`setRunApprovedEffects`/`getRunApprovedEffects` und `parentRunApprovedEffects`
(AgentTask) wechseln auf `Set<ApprovalGrantKey>`.

## Akzeptanzkriterien

- Run-Grant von einer plugin-api-READ-Karte: naechster READ-Call auto, naechster
  WRITE-Call fragt (und umgekehrt).
- Nach `rememberForRun` auf einer `config`/`self-modify`-Karte bleibt das Set leer
  (beobachtbar ueber `getRunApprovedEffects`).
- Bestehende runScopedApproval-Tests bleiben gruen (plain Effekte unveraendert).

## Key Files

- `src/core/tools/toolEffects.ts` (ApprovalGrantKey)
- `src/core/tool-execution/ToolExecutionPipeline.ts` (resolveGrantKey, Guard)
- `src/core/AgentTask.ts` (Typ parentRunApprovedEffects)
- `src/core/tool-execution/__tests__/runScopedApproval.test.ts` (Regression)
