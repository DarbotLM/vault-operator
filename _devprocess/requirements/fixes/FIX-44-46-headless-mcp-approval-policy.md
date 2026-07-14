# FIX-44-46: Zwei MCP-Write-Gates mit gegenläufigen Entscheidungen (Headless-Approval-Policy)

> **Item**: FIX-44-46
> **Epic**: EPIC-44
> **Refs**: ADR-153, FIX-44-26, FIX-44-47, FIX-44-48
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Created**: 2026-07-14

## Symptom

Die MCP-Oberfläche hat zwei Write-Gates, die sich widersprechen:

- Der Dispatcher (FIX-44-26) erlaubt `save_to_memory`/`update_memory`/`write_vault`, sobald der User "Allow write tools over MCP" einschaltet.
- `execute_vault_op` (`src/mcp/tools/executeVaultOp.ts`) baut eine per-Call-Pipeline OHNE `onApprovalRequired`. Seit der EPIC-44-Effekt-Reklassifizierung fallen damit `get_daily_note` mit `create=true` (jetzt note-edit) und `mark_for_memory` (jetzt self-modify/alwaysAsk) in den fail-closed-Zweig und werden pauschal mit "Operation denied by user" abgelehnt, auch wenn der User den Write-Toggle bewusst aktiviert hat.

Zwei Gates, zwei Wahrheiten, und eine Fehlermeldung, die eine User-Entscheidung behauptet, die nie stattgefunden hat.

## Root Cause

Kette: EPIC-44 reklassifiziert Tools effekt-basiert -> checkApproval schickt mehr Tools in askOrDeny -> executeVaultOp hat keinen Approval-Callback -> askOrDeny verweigert generisch ("denied by user") -> der Toggle `mcpAllowWriteTools`, der genau diese Zustimmung ausdrückt, wird im Pipeline-Pfad nirgends konsultiert. Der headless Kontext hatte keinen Weg, stehende User-Zustimmung auszudrücken; das Fehlen des Callbacks wurde mit Ablehnung durch den User verwechselt.

## Fix

**Explizite Headless-Approval-Policy** statt eines gefälschten `onApprovalRequired`:

1. `ToolExecutionPipeline` bekommt `setHeadlessApprovalPolicy(policy)` mit
   ```ts
   interface HeadlessApprovalPolicy {
       consentedEffects: ReadonlySet<ToolEffect>;  // hier: note-edit, vault-change
       consentGranted: boolean;                     // settings.mcpAllowWriteTools zur Callzeit
       consentSettingPath: string;                  // wire-facing Settings-Pfad
   }
   ```
2. Entscheidung in `askOrDeny`, nur wenn KEIN `onApprovalRequired` verdrahtet ist:
   - `config` / `self-modify` / unklassifiziert: immer abgelehnt, mit klarer Policy-Meldung (Selbst-Eskalations-Sperre bzw. fail-closed), die die Policy benennt statt "denied by user". Kein Scope-Grant und kein Toggle kann das öffnen.
   - Effekt in `consentedEffects`: erlaubt wenn `consentGranted`, sonst sauberer JSON-RPC-Fehler, der den exakten Settings-Pfad nennt.
   - Alle übrigen Effekte (web, mcp, subtask, skill, sandbox, recipe, plugin-api): abgelehnt mit Meldung, dass der headless MCP-Kontext keine User-Session zum Bestätigen hat.
   - Ohne gesetzte Policy bleibt das bisherige fail-closed-Verhalten unverändert (Agent-Pfad).
3. `executeVaultOp` setzt die Policy mit `consentedEffects = {note-edit, vault-change}` und `consentGranted = settings.mcpAllowWriteTools`. Damit entscheiden beide MCP-Gates konsistent aus derselben stehenden Zustimmung: `get_daily_note create=true` verhält sich wie `write_vault`, `mark_for_memory` bleibt wie `update_soul` immer gesperrt.
4. Doku in `docs/concepts/governance.md` (neuer Abschnitt zur externen MCP-Oberfläche).

Bewusst NICHT von der stehenden Zustimmung gedeckt: `config`, `self-modify` (Selbst-Eskalations-Sperre, EPIC-44-Kontrakt) sowie alles, was Geld ausgibt oder Daten exfiltrieren kann (web, mcp, sandbox, ...). Der Toggle heißt "Allow write tools", er deckt exakt Schreib-Effekte auf Vault-Inhalt und Vault-Struktur.

## Regression tests

`src/mcp/tools/__tests__/executeVaultOp.test.ts`:
- `get_daily_note` mit `create=true` und Toggle on: wird ausgeführt.
- `get_daily_note` mit `create=true` und Toggle off: sauberer Fehler, der "Allow write tools over MCP" und den Settings-Pfad nennt; Tool-Body läuft nicht.
- `mark_for_memory`: immer abgelehnt (Toggle on UND off), Meldung nennt die self-modify-Policy statt "denied by user".
- Bestand: read-Tools laufen weiter ungated; write-Tool ohne Toggle bleibt dicht.

## FIX-44-48: Breaking-Change-Kommunikation zu FIX-44-26 (hier mitgelöst)

FIX-44-26 hat `save_to_memory`/`update_memory` für Bestandsnutzer still abgeschaltet (Default off, kein Hinweis im Produkt, kein Release-Note-Pflichtpunkt). Maßnahmen:

1. **Breaking-Change-Absatz** in `docs/guides/connectors.md` (Memory/Write-Tier) und `docs/concepts/governance.md`, jeweils mit Namen des Toggles und Settings-Pfad.
2. **Release-Notes-Draft** `_devprocess/release-notes-drafts/3.2.4-mcp-write-gate.md` (deutsch), damit die nächsten Release Notes den Punkt sicher aufnehmen.
3. **Settings-Pfad in der Wire-Fehlermeldung.** Die bisherige Meldung ("Enable ... in Vault Operator settings") nannte keinen Pfad, und der Toggle existierte überhaupt nicht in der Settings-UI (nur als Settings-Feld). Deshalb: Toggle "Allow write tools over MCP" in der Connectors-UI ergänzt (`src/ui/settings/McpTab.ts`, Sektion Local connector; i18n en plus 8 Packs) und beide Fehlermeldungen (Dispatcher-Gate und Headless-Policy) nennen den exakten Pfad `Settings > Vault Operator > Customize > Connectors > Allow write tools over MCP` (wire-facing, englisch).

## Kontext

Adversarialer Multi-Agent-Review 2026-07-14, CONFIRMED. Verwandt: FIX-44-47 (Effekt-Deklaration der MCP-Definitionen mit Drift-Test).
