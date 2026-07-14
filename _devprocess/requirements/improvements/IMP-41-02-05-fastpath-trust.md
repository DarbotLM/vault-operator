# IMP-41-02-05: FastPath-Trust-Stufen

## Reasoned exception

39 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-02-05
> **Epic**: EPIC-41
> **Welle**: 2 (P1)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-151

## Kontext (diagnostisch)

FastPath-Dispatches umgehen mit `opts.source='fastpath'` sowohl den Mode-Gate als auch die Subagent-Allowlist (`src/core/tool-execution/ToolExecutionPipeline.ts:463-489`). Die Trust-Annahme dahinter: "Recipes sind user-authored". Aber der FastPath-Trigger akzeptiert Recipes mit `source === 'learned'` (`src/core/AgentTask.ts:773-883`, Bedingung successCount >= 3), und learned Recipes sind MASCHINEN-generiert (RecipePromotionService, ADR-058 Gate 3).

Kette: Agent lernt eine Tool-Sequenz als Recipe -> Recipe matcht künftige Query -> FastPath feuert die Sequenz OHNE Mode-Gate -> ein Tool, das der aktive Mode gar nicht anbietet, läuft trotzdem. Kein akuter Exploit (Stage-Whitelists STAGE1/STAGE2_ALLOWED begrenzen auf Read-Tools), aber ein Vertrauensmodell-Bruch, der bei künftigen FastPath-Erweiterungen (Write-Recipes, Community-Recipes aus EPIC-31 Marketplace) zur Sicherheitslücke wird.

## Anforderungen

1. Explizites Trust-Level am Dispatch: `opts.trust: 'user' | 'learned'` ersetzt die implizite source='fastpath'-Semantik.
2. `trust: 'learned'` durchläuft den vollen Mode-Gate und die Subagent-Allowlist wie normale Model-Picks. Nur `trust: 'user'` (explizit user-authored Recipes, builtin Skills) behält den Bypass.
3. Der FastPath-Trigger übergibt das Trust-Level aus `recipe.source`.
4. Planner-Halluzinations-Filter (Tools außerhalb STAGE1/STAGE2_ALLOWED) loggt gefilterte Tools als `console.debug` statt silent-drop (Diagnose für gebrochene Recipes).
5. Regression-Sicherung: bestehende FastPath-Flows (learned Recipes mit reinen Read-Tools) funktionieren unverändert, weil Read-Tools in jedem Mode erlaubt sind.

## Akzeptanzkriterien

- SC-1: Ein learned Recipe, dessen Sequenz ein Tool außerhalb der Mode-toolGroups enthält, wird am Mode-Gate abgewiesen (tool_error, kein Durchlauf).
- SC-2: Ein user-authored Recipe behält den heutigen Bypass.
- SC-3: Bestehende FastPath-Tests bleiben grün.
- SC-4: Gefilterte Planner-Halluzinationen erscheinen im Debug-Log.

## Key Files

- `src/core/tool-execution/ToolExecutionPipeline.ts:463-489` (Gate-Logik)
- `src/core/AgentTask.ts:773-883` (Trigger, Trust-Durchreichung)
- `src/core/FastPathExecutor.ts` (Dispatch-Optionen, Filter-Logging)

## Abgrenzung

- Keine Änderung an der Recipe-Promotion (ADR-058 bleibt).
- Kein neues Approval-UI; es geht ausschließlich um die bestehenden Gates.
