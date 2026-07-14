# PLAN-45: FEAT-44-01 Effekt-basiertes Approval-Gate

## Reasoned exception

385 Zeilen gegen Cap 50 (plan). Dieser Implementierungsplan entstand vor der DIA-3.6.0-Cap-Kalibrierung und dokumentiert Wellen, Datei-Anker und Akzeptanzkriterien, die während /coding als Fortschrittsnachweis dienten.

> Epic: EPIC-44. Spec: FEAT-44-01. Entscheidung: ADR-153.
> Branch: `feature/epic-44-approval-gate`
> Vorgehen: TDD (RED zuerst), Build und Deploy nach jedem Schritt.

---

## 1. Kontext

ADR-05 sichert seit 2026-02-17 zu: "Kein versehentlicher Bypass der Approval-Logik möglich."
Die Zusicherung gilt nicht. Die Approval-Logik in `checkApproval` ist vollständig und korrekt,
sie wird für die gefährlichsten Tools nur nie aufgerufen.

**Root Cause, Teil 1: der Gate-Eintritt.**

`ToolExecutionPipeline.ts:599` ist die einzige Aufrufstelle von `checkApproval`. Sie lässt nur
Tools durch, die sich selbst per `isWriteOperation = true` als Write deklarieren, plus die
Gruppen `mcp`, `subtask`, `sandbox`. Fünf Tools mit echten Seiteneffekten deklarieren `false`:

| Tool | Effekt |
|------|--------|
| `update_settings` | setzt `autoApproval.*` inkl. Master, `apply_preset permissive`, kann `enableCheckpoints` abschalten |
| `update_soul` | persistente Fakten in jeden künftigen System-Prompt |
| `manage_mcp_server` | MCP-Server add/update/remove plus sofortiger Connect |
| `mark_for_memory` | erzwingt Memory-Extraktion ins Langzeitgedächtnis |
| `get_daily_note` | `create=true` legt Ordner und Notiz an |

**Root Cause, Teil 2: die `agent`-Gruppe.**

Selbst wenn diese Tools das Gate erreichten, gibt `checkApproval` an Zeile 939 für die Gruppe
`agent` unbedingt `{ decision: 'auto' }` zurück, ohne den Master-Toggle zu konsultieren. In
dieser Gruppe liegen `update_settings`, `configure_model`, `manage_mcp_server`,
`mark_for_memory`.

**Kette bis zum Schaden:**

```
prompt-injizierter Turn
  -> find_tool (Gruppe agent, isWriteOperation=false, keine Karte)
  -> update_settings apply_preset=permissive (Gruppe agent, isWriteOperation=false, keine Karte)
  -> autoApproval.enabled=true + noteEdits/vaultChanges/mcp/skills/... = true
  -> ab hier ist jedes delete_file, write_file, use_mcp_tool auto-approved
```

Der Nutzer sieht dabei **keine einzige** Karte. Die MCP-Grenze kennt das Risiko und hat
`update_settings` auf eine Deny-Liste gesetzt (`executeVaultOp.ts:46-55`), der Haupt-Loop nicht.

Folge: Die Guards AUDIT-006 H-3 (Zeile 917-931) und M-7 (Zeile 967-973) liegen **innerhalb**
von `checkApproval` und sind unerreichbar. Sie sind korrekt geschrieben, nur nie ausgeführt.

**Zusätzliche Drift.** ADR-10 dokumentierte den Gate-Eintritt am 2026-02-23 als
`isWriteOperation || web || mcp || mode || subtask`. `web` und `mode` sind seither aus dem Gate
gefallen, `sandbox` kam dazu. Die Settings-Toggles "Read operations" und "Web operations" sind
dadurch wirkungslos, obwohl UI-Text und öffentliche Doku dem Nutzer Bestätigung zusichern.

---

## 2. Änderungen

### Schritt 0 (RED): `src/core/tool-execution/__tests__/approvalGate.test.ts` (neu)

Alle Tests schreiben, bevor Produktionscode fällt. Erwartung: 8 Tests RED.

- 5 Bypass-Regressionen: `update_settings`, `update_soul`, `manage_mcp_server`,
  `mark_for_memory`, `get_daily_note(create=true)` lösen unter Default-Settings
  (`autoApproval.enabled = false`) `onApprovalRequired` aus und führen ohne Approval nicht aus.
- Self-Escalation: `update_settings apply_preset permissive` ohne Approval mutiert
  `settings.autoApproval` nicht.
- `alwaysAsk`-Invariante: bei `enabled = true` und **allen** Flags true fragen `config` und
  `self-modify` trotzdem.
- Read-Regression: `read_file` zeigt bei `enabled = false` **keine** Karte.

### Schritt 1: `src/core/tools/toolMetadata.ts` -- Effekt-Registry

**NACHHER (neu):**

```ts
export type ToolEffect =
    | 'read' | 'ui'
    | 'note-edit' | 'vault-change'
    | 'config' | 'self-modify'
    | 'web' | 'mcp' | 'subtask' | 'skill' | 'sandbox' | 'plugin-api' | 'recipe';

/** Effekt darf vom Input abhängen (get_daily_note.create, call_plugin_api read/write). */
export type ToolEffectSpec = ToolEffect | ((input: Record<string, unknown> | undefined) => ToolEffect);

export const TOOL_EFFECTS: Record<string, ToolEffectSpec> = {
    // ... alle rund 63 Tools, migriert aus TOOL_GROUPS
    get_daily_note: (input) => (input?.create === true ? 'note-edit' : 'read'),

    // agent-Gruppe aufgeteilt:
    attempt_completion: 'ui', ask_followup_question: 'ui', update_todo_list: 'ui',
    open_note: 'ui', switch_agent: 'ui', find_tool: 'ui', read_agent_logs: 'ui',
    plan_presentation: 'ui', consult_flagship: 'ui',

    update_settings: 'config', configure_model: 'config', manage_mcp_server: 'config',

    mark_for_memory: 'self-modify', update_soul: 'self-modify', manage_source: 'self-modify',
};

export const EFFECT_POLICY: Record<ToolEffect, { key: keyof AutoApprovalConfig | null; alwaysAsk: boolean }> = {
    read:           { key: null,           alwaysAsk: false },  // immer auto, Master-unabhängig
    ui:             { key: null,           alwaysAsk: false },  // immer auto, Master-unabhängig
    'note-edit':    { key: 'noteEdits',    alwaysAsk: false },
    'vault-change': { key: 'vaultChanges', alwaysAsk: false },
    web:            { key: 'web',          alwaysAsk: false },
    mcp:            { key: 'mcp',          alwaysAsk: false },
    subtask:        { key: 'subtasks',     alwaysAsk: false },
    skill:          { key: 'skills',       alwaysAsk: false },
    sandbox:        { key: 'sandbox',      alwaysAsk: false },
    recipe:         { key: 'recipes',      alwaysAsk: false },
    'plugin-api':   { key: null,           alwaysAsk: false },  // Sonderfall, read/write per Input
    config:         { key: null,           alwaysAsk: true },   // NIE auto
    'self-modify':  { key: null,           alwaysAsk: true },   // NIE auto (M-7)
};
```

`read` und `ui` sind bewusst **Master-unabhängig** auto. Sonst würde bei
`autoApproval.enabled = false` (dem Default) jeder `read_file` eine Karte zeigen, weil Zeile 977
heute `cfg.enabled && cfg.read` verlangt. Das ist die Falle, die der Gate-Eintritt bisher
zufällig verdeckt hat.

### Schritt 2: `ToolExecutionPipeline.ts` -- Gate-Eintritt entfällt

**VORHER (Zeile 596-618):**

```ts
// 3. Auto-approve or request approval for write/mcp/mode/subtask operations
const toolGroup = TOOL_GROUPS[toolCall.name];
if (tool.isWriteOperation || toolGroup === 'mcp' || toolGroup === 'subtask' || toolGroup === 'sandbox') {
    const approval = await this.checkApproval(toolCall, extensions);
    if (approval.decision === 'rejected') {
        return this.errorResult(toolCall.id, approval.reason ?? 'Operation denied by user');
    }
    if (approval.decision === 'approved' && toolCall.name === 'call_plugin_api') {
        void this.maybeAutoPromotePluginApi(toolCall.input);
    }
}
```

**NACHHER:**

```ts
// 3. Approval: läuft für JEDEN Tool-Call. Ob eine Bestätigung nötig ist,
//    entscheidet ausschließlich checkApproval anhand der Effekt-Klasse (ADR-153).
const approval = await this.checkApproval(toolCall, extensions);
if (approval.decision === 'rejected') {
    return this.errorResult(toolCall.id, approval.reason ?? 'Operation denied by user');
}
if (approval.decision === 'approved' && toolCall.name === 'call_plugin_api') {
    void this.maybeAutoPromotePluginApi(toolCall.input);
}
```

### Schritt 3: `ToolExecutionPipeline.ts` -- `checkApproval` auf die Policy umstellen

**VORHER (Zeile 906-940, Auszug):**

```ts
const cfg = this.plugin.settings.autoApproval;
const group = TOOL_GROUPS[toolCall.name] ?? 'note-edit';

if (group === 'agent') {
    if (toolCall.name === 'update_settings') { /* AUDIT-006 H-3 Guard, unerreichbar */ }
    if (toolCall.name === 'configure_model') { /* AUDIT-037 H-2, unerreichbar */ }
    return { decision: 'auto' };
}
...
if (cfg.enabled) {
    if (group === 'read' && cfg.read) return { decision: 'auto' };
    ...
}
```

**NACHHER:**

```ts
const cfg = this.plugin.settings.autoApproval;
const effect = resolveToolEffect(toolCall.name, toolCall.input);   // undefined = unbekannt
const policy = effect ? EFFECT_POLICY[effect] : undefined;

// Unbekanntes Tool: fail-closed, immer fragen. Kein Fallback auf eine harmlose Klasse.
if (!policy) {
    return await this.askOrDeny(toolCall, extensions, `unclassified tool ${toolCall.name}`);
}

// config und self-modify sind NIE auto-approvierbar (ersetzt AUDIT-006 H-3 + M-7).
if (policy.alwaysAsk) {
    return await this.askOrDeny(toolCall, extensions, effect);
}

// read und ui: immer auto, unabhängig vom Master-Toggle.
if (policy.key === null && effect !== 'plugin-api') {
    return { decision: 'auto' };
}

if (cfg.enabled) {
    if (effect === 'plugin-api') {
        const isWriteCall = this.isPluginApiWriteCall(toolCall);
        if (!isWriteCall && cfg.pluginApiRead) return { decision: 'auto' };
        if (isWriteCall && cfg.pluginApiWrite) return { decision: 'auto' };
    } else if (effect === 'skill' && cfg.skills) {
        // AUDIT-034 L-17 Trusted-Source-Gate für invoke_skill bleibt unverändert
        ...
    } else if (policy.key && cfg[policy.key]) {
        return { decision: 'auto' };
    }
}

return await this.askOrDeny(toolCall, extensions, effect);
```

`askOrDeny` kapselt das bereits dreifach duplizierte Fail-Closed-Muster (Zeile 925-929,
933-937, 958-962, 968-972, 1028-1034): kein Callback gleich `rejected` mit `console.warn`,
sonst `onApprovalRequired`.

Der L-17-Trusted-Source-Zweig für `invoke_skill` (Zeile 983-1015) wird **unverändert**
übernommen. Die `sandbox`-Diagnose-Log-Zeile (947-957) entfällt, weil sie eine Sonderbehandlung
war, die die Policy jetzt generisch abdeckt.

### Schritt 4: `src/core/tools/BaseTool.ts` -- Semantik von `isWriteOperation` korrigieren

**VORHER (Zeile 27-29):**

```ts
/** Whether this tool modifies the vault. Determines if approval and checkpoints are needed. */
abstract readonly isWriteOperation: boolean;
```

**NACHHER:**

```ts
/**
 * Whether this tool modifies vault files. Steuert Checkpoint-Snapshot und
 * Read-Cache-Invalidierung. NICHT die Approval-Entscheidung: die trifft
 * ausschließlich die zentrale Effekt-Registry (ADR-153, TOOL_EFFECTS).
 */
abstract readonly isWriteOperation: boolean;
```

Kein Verhaltenswechsel, aber der Kommentar ist heute die Quelle des Missverständnisses, das
den Bug erzeugt hat.

### Schritt 5: `src/core/tools/dynamic/DynamicToolFactory.ts` -- Selbstdeklaration ignorieren

**VORHER (Zeile 32):**

```ts
this.isWriteOperation = definition.isWriteOperation ?? false;
```

**NACHHER:**

```ts
// ADR-153: ein Skill deklariert seine eigene Approval-Klasse nicht. Code-Module
// führen sandboxed Code aus und werden über den Effekt 'sandbox' gegatet.
// isWriteOperation steuert hier nur noch Checkpoint/Cache.
this.isWriteOperation = definition.isWriteOperation ?? false;
```

plus in `resolveToolEffect`: jeder Toolname mit Präfix `custom_` gleich Effekt `sandbox`.

### Schritt 6: Drift-Test `src/core/tools/__tests__/toolEffectCompleteness.test.ts` (neu)

- **Vollständigkeit:** iteriert über die `ToolRegistry`, schlägt fehl, sobald ein
  registriertes Tool keinen `TOOL_EFFECTS`-Eintrag hat.
- **CUD-Pin:** Snapshot der bestätigungspflichtigen Tool-Menge. Verschiebt jemand ein Tool von
  `note-edit` nach `read`, muss er den Snapshot bewusst ändern.

---

## 3. Dateien-Zusammenfassung

| Datei | Änderung | Risiko |
|-------|-----------|--------|
| `src/core/tools/toolMetadata.ts` | `TOOL_EFFECTS` + `EFFECT_POLICY` + `resolveToolEffect` (neu) | Mittel. Klassifikation aller 63 Tools, Flüchtigkeitsfehler möglich. Der Vollständigkeits-Test fängt fehlende, der CUD-Pin falsche Einträge. |
| `src/core/tool-execution/ToolExecutionPipeline.ts` | Gate-Eintritt raus, `checkApproval` auf Policy, `TOOL_GROUPS` raus, `askOrDeny` extrahiert | **Hoch.** Zentraler Choke-Point jedes Tool-Calls. Voll durch die neue Suite plus die bestehende `audit034-fixes.test.ts` abgedeckt. |
| `src/core/tools/BaseTool.ts` | nur Doc-Kommentar | Keins. |
| `src/core/tools/dynamic/DynamicToolFactory.ts` | Effekt `sandbox` für `custom_*` | Niedrig. Skill-Code-Tools fragen künftig. Beabsichtigt. |
| `src/core/tool-execution/__tests__/approvalGate.test.ts` | neu, 8+ Tests | Keins. |
| `src/core/tools/__tests__/toolEffectCompleteness.test.ts` | neu, 2 Tests | Keins. |

---

## 4. Nicht betroffen (Blast-Radius)

Explizit **nicht** angefasst:

- `src/ui/AgentSidebarView.ts`. Die gedriftete UI-Gruppen-Kopie (`getToolGroup`, Zeile
  5470-5485) und der Always-allow-Button bleiben, wie sie sind. Das ist FIX-44-03. Die Karte
  zeigt für die neu gegateten Tools zunächst das falsche Label ("Note edits"), was
  unschön, aber nicht unsicher ist: sie fragt.
- `src/ui/settings/PermissionsTab.ts`. Toggles unverändert.
- `src/core/sandbox/SandboxBridge.ts`. Writes innerhalb eines bereits bestätigten Skripts
  bleiben ungegatet. Das ist FIX-44-04.
- `src/core/skills/SelfAuthoredSkillLoader.ts`. `source: pro`-Spoofing bleibt offen. Das ist
  FIX-44-05.
- `src/core/AgentTask.ts`. Callback-Verdrahtung und Subtask-Vererbung sind korrekt und bleiben.
- `src/mcp/`. Die MCP-Grenze ist bereits fail-closed.
- `AutoApprovalConfig` in `settings.ts` und die Defaults. Keine Migration nötig, keine neuen
  Felder. Bestehende `data.json` verhalten sich unverändert.

---

## 5. Verifikation

1. `npm run build` -- tsc clean, Deploy clean. **Immer Schritt 1.**
2. `npx vitest run` -- volle Suite grün. Baseline vor dem Fix aufnehmen (aktuell rund 4218
   passed plus 1 expected fail), Regressionen sind ein Blocker.
3. Neue Suite: 8 Bypass- und Policy-Tests plus 2 Drift-Tests, alle vor dem Fix RED, danach
   GREEN.
4. Bestehende `src/core/tool-execution/__tests__/audit034-fixes.test.ts` bleibt grün
   (deckt heute nur `configure_model` ab, weil das der einzige erreichbare Guard war).
5. Manuelle Live-Verifikation im Vault, gegen die Kette aus dem Kontext:
   - `update_settings apply_preset permissive` anfordern: Karte muss erscheinen, Deny muss die
     Settings unverändert lassen.
   - `read_file` in einer normalen Konversation: **keine** Karte (Read-Regression).
   - `write_file`: Karte wie bisher.
6. `npm run lint` -- ESLint plus obsidianmd 0 Errors.
7. Perf-Check: read-heavy Konversation (10 Reads), keine spürbare Latenz. `checkApproval` ist
   ein Settings-Lookup ohne IO.

## 6. Offener Entscheidungspunkt

Nach dem Fix greift der Toggle "Web operations" zum ersten Mal wirklich. Beim Default
`web: false` bedeutet das eine Karte pro `web_fetch` / `web_search`.

- **(a) Toggle scharf schalten, Default `false`.** Ehrlich gegenüber Doku und UI, deckt den
  Exfiltrations-Pfad ab. Mehr Reibung in Recherche-Skills.
- **(b) Default auf `web: true`.** Verhalten bleibt wie heute, Doku und UI-Text werden
  korrigiert.

Empfehlung: **(a)**. Web-Egress ist der Pfad, über den Vault-Inhalte das Gerät verlassen. Das
gehört unter dieselbe Kontrolle wie ein Delete. Reversibel durch das Kippen einer Default-Zeile.

---

## 7. Umsetzung (2026-07-11, Done)

Branch `feature/epic-44-approval-gate`, TDD. Abweichungen vom Plan, jeweils mit Grund:

**Registry als eigenes Modul.** Geplant war `toolMetadata.ts`. Tatsächlich liegt sie in
`src/core/tools/toolEffects.ts`, weil sowohl die Pipeline als auch die Sidebar sie importieren
müssen. Ein eigenes Modul hält beide zyklenfrei.

**Teil von FIX-44-03 zwingend vorgezogen.** Der Plan wollte die UI unangetastet lassen und
das falsche Karten-Label in Kauf nehmen. Das ging nicht: Sobald `update_settings` zum ersten
Mal eine Karte zeigt, greift die gedriftete UI-Map, und ein Klick auf "Always allow" hätte
still `autoApproval.noteEdits` plus den Master-Schalter gesetzt. Der Nutzer glaubt, er gibt
eine Settings-Änderung frei, und gibt in Wahrheit alle Notiz-Schreibzugriffe frei. Diese
Regression hätte der Fix selbst eingebaut. Deshalb: Die Karte konsumiert jetzt dieselbe
Registry, und für `config` und `self-modify` wird der "Always allow"-Button gar nicht mehr
gerendert, weil es dort nichts dauerhaft zu erlauben gibt. Offen aus FIX-44-03 bleiben die
Entkopplung des Master-Flips, das Confirm-Modal für High-Risk und die toten Toggles.

**Zwei Effekt-Korrekturen aus dem Prinzip.** Beim Klassifizieren fielen zwei
Fehlklassifikationen auf, die genau das sind, wogegen ADR-153 antritt:
`invoke_mcp_server` lag auf `skill` (der skills-Toggle hebelte damit den mcp-Toggle aus) und
`run_skill_script` ebenfalls auf `skill`, obwohl es fremden Skript-Code mit voller
SandboxBridge ausführt. Jetzt `mcp` beziehungsweise `sandbox`.

**Drift gefunden.** `find_notes_by_type` und `set_block_anchors` fehlten in der alten
`TOOL_GROUPS`-Map, `render_presentation` war eine Karteileiche ohne Tool. Genau diese Drift
verhindert der neue Vollständigkeits-Test künftig.

**Die Read-Falle war real.** Ohne die Master-unabhängige Auto-Regel für `read` und `ui` hätte
der Fix bei Default-Settings (Master aus) jeden `read_file` eine Karte zeigen lassen. Der alte
Gate-Eintritt hatte das zufällig verdeckt.

### Verifikation

| Gate | Ergebnis |
|------|----------|
| `npx tsc --noEmit` | clean |
| `npx vitest run` | 400/400 Dateien, 4207 passed, 1 expected fail (vorbestehend), 0 Regressionen |
| Neue Tests | `approvalGate.test.ts` 47 (21 davon RED vor dem Fix), `toolEffectCompleteness.test.ts` 11 |
| `npm run build` | clean, main.js 4.6 MB, Deploy clean |
| ESLint (geänderte Dateien) | 0 Errors |

### Offen

Live-Verifikation im Vault durch den Nutzer: `update_settings apply_preset permissive`
anfordern (Karte muss erscheinen, Deny muss die Settings unangetastet lassen), normaler
`read_file` (keine Karte), `write_file` (Karte wie bisher).
