# FIX-44-47: MCP_WRITE_TOOLS ist eine fail-open Hand-Allowlist ohne Drift-Test

> **Item**: FIX-44-47
> **Epic**: EPIC-44
> **Refs**: ADR-153, FIX-44-26, FIX-44-27
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-14

## Symptom

Die Write-Klassifikation der externen MCP-Oberfläche (Bearer-Token, erreichbar lokal und über den Cloudflare-Relay) lebt in einer hand-gepflegten Allowlist `MCP_WRITE_TOOLS` (`src/mcp/tools/index.ts:231`, vor diesem Fix). Ein persistierendes MCP-Tool, das dort fehlt, gilt als Read und wird ungated exponiert. Nichts erzwingt Vollständigkeit: kein Compile-Fehler, kein Test. Das ist exakt das Drift-Muster, das ADR-153 agent-seitig mit TOOL_EFFECTS plus toolEffectCompleteness.test.ts eliminiert hat.

Zusätzlich deckt der FIX-44-27-Checkpoint nur `handleWriteVault` ab. `save_to_memory` und `update_memory` mutieren Langzeitgedächtnis ohne Karte und ohne Checkpoint.

## Root Cause

Kette: Neues MCP-Tool wird in `handlers` (Dispatcher) und `TOOLS` (Definitionen) registriert, aber niemand denkt an `MCP_WRITE_TOOLS` -> Default-Klassifikation ist Read -> Tool läuft für jeden Bearer-Token-Inhaber ungated. Die Klassifikation ist eine Behauptung neben der Registrierung statt ein Pflichtfeld an ihr.

## Fix

1. **Pflichtfeld `effect` an jeder MCP-Tool-Definition.** `McpToolDefinition` (`src/mcp/types.ts`) bekommt ein verpflichtendes Feld `effect: McpToolEffect` mit vier Klassen:
   - `read`: keine persistente Mutation. Ungated.
   - `session`: persistiert ausschließlich Konversations-Verlauf/Session-Buchführung des Aufrufers (`sync_session`, `save_conversation`, `close_conversation`). Ungated by design; der Dispatcher schreibt dieselbe Klasse von History-Rows selbst als Auto-Tracking für jeden Call, und die Sync-Modi (Auto/Manual je Provider) sind eigene User-Konfiguration.
   - `dispatch`: nur `execute_vault_op`. Kein pauschales Dispatcher-Gate, weil die Operation erst zur Laufzeit feststeht; die Governance läuft pro Operation in der ToolExecutionPipeline über TOOL_EFFECTS plus Headless-Policy (FIX-44-46).
   - `write`: mutiert Vault-Inhalt oder Langzeitgedächtnis (`write_vault`, `save_to_memory`, `update_memory`). Gated hinter `settings.mcpAllowWriteTools` (default off).
2. **Gate abgeleitet statt hand-gepflegt.** Definitionen ziehen nach `src/mcp/toolDefinitions.ts` (zyklusfrei importierbar); `MCP_WRITE_TOOLS` wird daraus abgeleitet (`effect === 'write'`). `resolveMcpToolEffect(name)` liefert für unbekannte Tools oder fehlende Deklaration (JS-Randfall) **`write`, also fail-closed**. Der Dispatcher gated über `resolveMcpToolEffect`, nicht mehr über die Hand-Liste.
3. **Drift-Test** `src/mcp/__tests__/mcpToolEffects.test.ts`:
   - Jeder Dispatcher-Handler hat genau eine TOOLS-Definition und umgekehrt (Handler-Namen exportiert als `MCP_REGISTERED_TOOL_NAMES`).
   - Jede Definition trägt ein explizites, gültiges `effect` (Runtime-Guard gegen Fixtures/Casts).
   - Pin-Snapshots: die read-, session- und dispatch-Mengen sind eingefroren (analog CUD-Pin in toolEffectCompleteness). Ein neues Tool, das ungated laufen will, erfordert eine bewusste Snapshot-Änderung.
   - Fail-closed-Nachweis: `resolveMcpToolEffect('undeclared_tool')` ergibt `write`; eine Fixture-Definition ohne `effect` ebenso.
4. **Checkpoint-Frage geklärt (Memory-Writes).** `save_to_memory`/`update_memory` persistieren über `FactStore` in die user-globale sql.js-Datenbank `{vault-parent}/.obsidian-agent/memory.db` (via `MemoryDB` -> `KnowledgeDB`, Storage-Mode `global`). Die liegt **außerhalb des Vaults**; der GitCheckpointService snapshottet ausschließlich Vault-Dateien in das Shadow-Repo. Ein Pre-Write-Checkpoint ist hier also technisch nicht anwendbar. Undo-Pfad ist die Fakten-Verwaltung im Memory-Tab (Fakt löschen); jeder Insert ist ein additiver einzelner Fakt, kein destruktives Überschreiben. Das steht als Kontrakt-Kommentar an der Effekt-Deklaration. `write_vault` (Vault-Datei-Ziele) behält den FIX-44-27-Checkpoint.

## Regression tests

`src/mcp/__tests__/mcpToolEffects.test.ts` (Drift, Pins, fail-closed) und `src/mcp/tools/__tests__/index.writeGate.test.ts` (Gating: write-Tool mit Toggle off wird mit Settings-Pfad-Fehlermeldung abgelehnt, mit Toggle on dispatcht; read-Tool bleibt ungated).

## Kontext

Adversarialer Multi-Agent-Review 2026-07-14, CONFIRMED. Verwandt: FIX-44-46 (Headless-Policy für execute_vault_op), FIX-44-48 (Breaking-Change-Kommunikation zu FIX-44-26).
