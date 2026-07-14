# FEAT-44-01: Effekt-basiertes Approval-Gate

## Reasoned exception

196 Zeilen gegen Cap 65 (feature). Diese Feature-Spec entstand vor der DIA-3.6.0-Cap-Kalibrierung und trägt Success-Criteria, NFRs und Architecture-Considerations, die die Architektur-Phase und der Coding-Handoff brauchten. Kürzung würde Nachvollziehbarkeit für den Implementierungsstand verlieren.

> Status/Phase im BACKLOG. Epic: EPIC-44. Entscheidung: ADR-153.

## Anforderung

Kein Tool mit CUD-Effekt (Create, Update, Delete an Vault, Dateisystem oder Konfiguration)
erreicht `tool.execute()`, ohne dass `checkApproval` eine Entscheidung getroffen hat. Der
Effekt eines Tools wird zentral deklariert und nicht vom Tool selbst behauptet. Ein Tool ohne
Effekt-Deklaration ist bestätigungspflichtig.

Damit werden die fünf bestätigten Bypässe geschlossen (`update_settings`, `update_soul`,
`manage_mcp_server`, `mark_for_memory`, `get_daily_note`) und die zwei toten Schutz-Guards
(AUDIT-006 H-3, M-7) erreichbar.

## Root Cause (zwei Teile)

**Teil 1, der Gate-Eintritt.** `ToolExecutionPipeline.ts:599` lässt nur Tools zur Prüfung zu,
die `isWriteOperation = true` deklarieren, plus die Gruppen `mcp`, `subtask`, `sandbox`. Fünf
Tools mit Seiteneffekten deklarieren `false` und laufen vorbei.

**Teil 2, die `agent`-Gruppe.** Selbst wenn diese Tools das Gate erreichten, gibt der
`agent`-Zweig in `checkApproval` (Zeile 939) unbedingt `{ decision: 'auto' }` zurück, ohne den
Master-Toggle zu konsultieren. In dieser Gruppe liegen heute `update_settings`,
`configure_model`, `manage_mcp_server` und `mark_for_memory`. Ein Kommentar an
`ToolExecutionPipeline.ts:210` hält das sogar fest: "memory store (not the vault), 'agent'
keeps them auto-approvable".

Beide Teile müssen fallen. Das Gate zu öffnen reicht nicht.

## Umfang

### 1. Effekt-Registry (eine Quelle der Wahrheit)

Neu in `src/core/tools/toolMetadata.ts`:

```ts
export type ToolEffect =
    | 'read'          // keine Mutation, kein Egress
    | 'ui'            // reine Loop-/UI-Steuerung, nichts wird persistiert
    | 'note-edit'     // Notizinhalt CUD
    | 'vault-change'  // Vault-Struktur CUD (delete, move, create folder, office, zip, checkpoint-restore)
    | 'config'        // Plugin- oder Agent-Konfiguration CUD          <- NEU
    | 'self-modify'   // Persona, Memory, eigener Source-Code
    | 'web'           // Netzwerk-Egress
    | 'mcp' | 'subtask' | 'skill' | 'sandbox' | 'plugin-api' | 'recipe';

// Effekt darf vom Input abhängen (get_daily_note create, call_plugin_api read/write)
export type ToolEffectSpec = ToolEffect | ((input: unknown) => ToolEffect);

export const TOOL_EFFECTS: Record<string, ToolEffectSpec> = { ... };
```

`TOOL_GROUPS` in der Pipeline entfällt und wird durch `TOOL_EFFECTS` ersetzt. Die UI-Kopie in
`AgentSidebarView.getToolGroup()` konsumiert dieselbe Registry (Details in FIX-44-03).

### 2. Effekt-Policy (was ist auto-approvierbar)

```ts
const EFFECT_POLICY: Record<ToolEffect, { key: keyof AutoApprovalConfig | null; alwaysAsk: boolean }> = {
    read:           { key: null, alwaysAsk: false },  // immer auto, unabhängig vom Master
    ui:             { key: null, alwaysAsk: false },  // immer auto, unabhängig vom Master
    'note-edit':    { key: 'noteEdits',    alwaysAsk: false },
    'vault-change': { key: 'vaultChanges', alwaysAsk: false },
    web:            { key: 'web',          alwaysAsk: false },
    mcp:            { key: 'mcp',          alwaysAsk: false },
    subtask:        { key: 'subtasks',     alwaysAsk: false },
    skill:          { key: 'skills',       alwaysAsk: false },
    sandbox:        { key: 'sandbox',      alwaysAsk: false },
    recipe:         { key: 'recipes',      alwaysAsk: false },
    'plugin-api':   { key: 'pluginApiRead' | 'pluginApiWrite', alwaysAsk: false },  // input-abhängig, wie heute
    config:         { key: null, alwaysAsk: true },   // NIE auto
    'self-modify':  { key: null, alwaysAsk: true },   // NIE auto (M-7)
};
```

Regeln:

- `read` und `ui` sind **immer** auto, auch unabhängig vom Master-Toggle. Sonst würde bei
  `autoApproval.enabled = false` (dem Default) jeder `read_file` eine Karte zeigen und das
  Plugin unbenutzbar machen.
- Alle mutierenden und egress-fähigen Effekte: `cfg.enabled && cfg[key]` gleich auto, sonst
  Karte.
- `config` und `self-modify` fragen **immer**. Kein Toggle, keine Eskalation, auch nicht über
  die Session-Stufe aus FEAT-44-02. Das ist die Sperre gegen Selbst-Eskalation.

### 3. Gate-Eintritt entfällt

`ToolExecutionPipeline.ts:598-618`: Die Bedingung fällt weg, `checkApproval` läuft auf jedem
Tool-Call. `isWriteOperation` bleibt erhalten, aber nur noch als Trigger für
Checkpoint-Snapshot (Zeile 637) und Cache-Invalidierung (Zeile 624). Für die
Approval-Entscheidung ist es nicht mehr maßgeblich. Der Kommentar an `BaseTool.ts:27-29`
("determines if approval and checkpoints are needed") wird entsprechend korrigiert.

### 4. Die `agent`-Gruppe wird aufgeteilt

| Tool | heute | neu |
|------|-------|-----|
| `attempt_completion`, `ask_followup_question`, `update_todo_list`, `open_note`, `switch_agent`, `find_tool`, `read_agent_logs`, `plan_presentation`, `consult_flagship` | agent (auto) | `ui` (auto) |
| `update_settings`, `configure_model`, `manage_mcp_server` | agent (auto) | `config` (immer fragen) |
| `mark_for_memory` | agent (auto) | `self-modify` (immer fragen) |
| `update_soul`, `manage_source` | self-modify (unerreichbar) | `self-modify` (immer fragen, jetzt erreichbar) |
| `get_daily_note` | read (auto, erzeugt aber) | `input.create ? 'note-edit' : 'read'` |

Der bestehende AUDIT-006-H-3-Guard (Zeile 917-931) wird durch `config: alwaysAsk` redundant und
entfällt. `configure_model` behält sein Always-Ask-Verhalten (AUDIT-037 H-2), jetzt über die
Policy statt über einen Sonderfall.

### 5. Unbekannt gleich fragen

Ein Tool ohne Eintrag in `TOOL_EFFECTS` wird wie `alwaysAsk: true` behandelt. Kein Fallback auf
`note-edit`, kein Fallback auf `read`.

Dynamisch geladene Skill-Code-Tools (`custom_*`) deklarieren ihre Klasse heute selbst
(`DynamicToolFactory.ts:32`, Default `false`). Sie bekommen fest den Effekt `sandbox`, weil sie
sandboxed Code ausführen. Die Selbstdeklaration wird ignoriert.

### 6. Drift-Test als Vertrag

- **Vollständigkeit:** Test iteriert über die `ToolRegistry` und schlägt fehl, sobald ein
  registriertes Tool keinen `TOOL_EFFECTS`-Eintrag hat.
- **CUD-Pin:** Test pinnt die Menge der bestätigungspflichtigen Tools als Snapshot. Wer ein
  Tool von `note-edit` nach `read` verschiebt, muss den Snapshot bewusst ändern.
- **Self-Escalation:** Test beweist, dass `update_settings` mit `apply_preset permissive` unter
  Default-Settings eine Karte auslöst und ohne Approval nicht ausführt.

## Verhaltensänderungen (bewusst)

| Änderung | Wirkung | Bewertung |
|-----------|---------|-----------|
| `update_settings`, `manage_mcp_server`, `configure_model`, `update_soul`, `mark_for_memory` fragen | Agent kann sich nicht mehr selbst eskalieren | Kern des Features |
| `get_daily_note create=true` fragt | Ein Create mehr im Prompt | korrekt |
| `web_fetch` / `web_search` fragen jetzt bei `web = false` (Default) | Bisher liefen sie **nie** durch eine Prüfung, obwohl UI und Doku Bestätigung zusichern | **Entscheidungspunkt**, siehe unten |
| `switch_mode` fragt bei `mode = false` | Bisher wirkungslos. Modes sind durch Skills überholt, geringe Last | akzeptabel |
| Skill-Code-Tools (`custom_*`) fragen | Bisher konnte ein vault-abgelegtes Skill ein ungegatetes Write-Tool registrieren | Kern des Features |

**Entscheidungspunkt `web`:** Heute ist der Toggle "Web operations" inert, `web_fetch` läuft
immer ohne Karte. Nach dem Fix greift der Toggle. Beim Default `web: false` bedeutet das eine
Karte pro Web-Zugriff, was Recherche-Skills spürbar bremst. Zwei Optionen:

- **(a) Toggle scharf schalten, Default `false` lassen.** Ehrlich gegenüber Doku und UI,
  deckt den Exfiltrations-Pfad ab (relevant fürs Haftungsziel). Mehr Reibung.
- **(b) Default auf `web: true` heben.** Verhalten bleibt wie heute, Doku und UI-Text werden
  auf "Web läuft ohne Rückfrage" korrigiert.

Empfehlung: (a). Web-Egress ist der Pfad, über den Vault-Inhalte das Gerät verlassen; das
gehört unter dieselbe Nutzerkontrolle wie ein Delete. Die Reibung kostet einen Toggle.

## Akzeptanzkriterien

1. `npm run build` tsc clean, Deploy clean. Vollständige Suite grün.
2. Unter Default-Settings (`autoApproval.enabled = false`) löst jedes Tool mit Effekt
   `note-edit`, `vault-change`, `config`, `self-modify`, `mcp`, `subtask`, `skill`, `sandbox`,
   `recipe`, `plugin-api` (write), `web` eine Approval-Karte aus. Test pro Effekt-Klasse.
3. `update_settings apply_preset permissive` führt ohne Approval **nicht** aus, weder über
   `set` auf `autoApproval.*` noch über `apply_preset`, noch über irgendeinen anderen
   `WRITABLE_PATHS`-Eintrag (inkl. `enableCheckpoints`).
4. `update_soul` und `mark_for_memory` fragen unter allen Einstellungen. Es gibt keinen
   Settings-Pfad, der sie auto-approviert.
5. Ein registriertes Tool ohne `TOOL_EFFECTS`-Eintrag lässt den Vollständigkeits-Test
   fehlschlagen und würde zur Laufzeit fragen (beides getestet).
6. Ein Skill-Code-Tool, das `isWriteOperation: false` deklariert, fragt trotzdem.
7. `read_file` und die übrigen Read-Tools zeigen **keine** Karte, auch bei
   `autoApproval.enabled = false`. Regressionsschutz gegen die Read-Falle.
8. Kein messbarer Latenz-Regress im read-heavy Loop (checkApproval läuft jetzt auf jedem
   Call). Messung gegen einen Read-Batch, Schwelle im Test.

## Tests (TDD, RED zuerst)

Neu: `src/core/tool-execution/__tests__/approvalGate.test.ts`

- Bypass-Regression pro Tool: `update_settings`, `update_soul`, `manage_mcp_server`,
  `mark_for_memory`, `get_daily_note(create)` fragen unter Default (5 Tests, alle RED vor dem Fix).
- Self-Escalation: `apply_preset permissive` ohne Approval führt nicht aus.
- Effekt-Policy-Matrix: pro Effekt-Klasse auto vs. ask unter Default und unter Master-an.
- `alwaysAsk`-Invariante: `config` und `self-modify` sind auch bei `enabled = true` und allen
  Flags true nicht auto-approvierbar.
- Vollständigkeit: jedes Tool der `ToolRegistry` hat einen Effekt.
- Unbekanntes Tool fragt (fail-closed).
- Dynamic-Tool-Clamp: selbstdeklariertes `isWriteOperation: false` wird ignoriert.

## Key Files

- `src/core/tool-execution/ToolExecutionPipeline.ts` (Gate-Eintritt 598-618, `checkApproval` 902-1035, `TOOL_GROUPS` 135-252)
- `src/core/tools/toolMetadata.ts` (neue `TOOL_EFFECTS` + `EFFECT_POLICY`)
- `src/core/tools/BaseTool.ts` (`isWriteOperation` auf Checkpoint/Cache zurückgestutzt)
- `src/core/tools/dynamic/DynamicToolFactory.ts` (Selbstdeklaration ignorieren)
- `src/core/tools/ToolRegistry.ts` (Hook für den Vollständigkeits-Test)

## Nicht im Scope

- Session-Stufe (FEAT-44-02). Dieses Item liefert nur `auto | approved | rejected` wie heute.
- UI-Karte und die gedriftete Gruppen-Kopie (FIX-44-03).
- Sandbox-Bridge-Writes nach der Bestätigung (FIX-44-04). Dieses Item gatet den Aufruf, nicht
  die Writes innerhalb des Skripts.
- `source: pro`-Spoofing (FIX-44-05).
