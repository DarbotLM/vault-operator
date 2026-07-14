# ADR-153: Effekt-basiertes Approval-Gate (Gate-Eintritt entfällt, Effekt zentral deklariert)

## Reasoned exception

226 Zeilen gegen Cap 60 (adr). Dieses ADR entstand vor der DIA-3.6.0-Cap-Kalibrierung und dokumentiert Kontext, Alternativen und Konsequenzen einer realen Architekturentscheidung im vollen MADR-Format (globale CLAUDE.md Abschnitt F). Kürzung würde die Entscheidungsbegründung für künftige Wartung verlieren.

**Datum:** 2026-07-11
**Status:** Accepted
**Entscheider:** Sebastian Hanke
**Bezug:** ADR-05 (Fail-Closed Approval), ADR-10 (Permissions Audit), ADR-01 (Central Tool Execution Pipeline), ADR-114 (Autonomie-Governance)
**Quelle:** Approval-Vollanalyse 2026-07-11 (6 Mapping-Dimensionen, 35 adversarial gegenverifizierte Befunde)

---

## Kontext

ADR-05 hat am 2026-02-17 als Konsequenz festgeschrieben: "Kein versehentlicher Bypass der
Approval-Logik möglich." Die Analyse vom 2026-07-11 zeigt, dass diese Zusicherung heute
nicht gilt.

### Der Gate-Eintritt

Die gesamte Approval-Entscheidung hängt an einer Bedingung in der Pipeline:

```ts
// src/core/tool-execution/ToolExecutionPipeline.ts:599
const toolGroup = TOOL_GROUPS[toolCall.name];
if (tool.isWriteOperation || toolGroup === 'mcp' || toolGroup === 'subtask' || toolGroup === 'sandbox') {
    const approval = await this.checkApproval(toolCall, extensions);
    ...
}
```

Zeile 600 ist die einzige Aufrufstelle von `checkApproval`. Ob ein Tool überhaupt geprüft
wird, entscheiden zwei unabhängige Quellen:

1. `isWriteOperation`, ein Boolean, das **jedes Tool über sich selbst deklariert** (ein Flag am
   Tool-Basistyp).
2. `TOOL_GROUPS`, eine handgepflegte Namens-Map in der Pipeline.

Die eigentliche Entscheidungslogik in `checkApproval` (Zeile 902 bis 1035) ist korrekt und
vollständig: Master-Toggle, Gruppen-Flags, Always-Ask-Carve-Outs, Fail-Closed ohne Callback.
Sie wird für die betroffenen Tools nur nie aufgerufen.

### Was dadurch offen steht

Fünf Tools mit echten Seiteneffekten deklarieren `isWriteOperation = false` und erreichen das
Gate deshalb unter **keiner** Einstellung, auch nicht im striktesten Default
(`autoApproval.enabled = false`):

| Tool | Effekt ohne jede Bestätigung |
|------|-------------------------------|
| `update_settings` | `apply_preset permissive` setzt `autoApproval.enabled` plus alle Gruppen-Flags auf true. Kann `enableCheckpoints` abschalten, also die Undo-Sicherung. |
| `update_soul` | Persistiert Verhaltens-Fakten in die L2-Soul, die in jeden künftigen System-Prompt injiziert wird. |
| `manage_mcp_server` | Registriert einen beliebigen MCP-Server, persistiert ihn, öffnet sofort die Verbindung. `update` hat keinen Built-in-Guard. |
| `mark_for_memory` | Erzwingt Memory-Extraktion der aktuellen Konversation ins Langzeitgedächtnis. |
| `get_daily_note` | `create = true` legt Ordner und Notiz an. Ein Create außerhalb des Gates. |

Damit sind zwei bereits geschriebene Schutz-Guards toter Code, weil beide **innerhalb** von
`checkApproval` liegen:

- der Anti-Self-Escalation-Guard aus AUDIT-006 H-3 (Zeile 917 bis 931), der `apply_preset` und
  Schreibzugriffe auf `autoApproval.*` bestätigungspflichtig machen soll;
- der M-7-Vertrag "Self-modification tools always require human approval" (Zeile 965 bis 973),
  der für `update_soul` nie greift.

Die schwerste Folge: Der Agent kann sein eigenes Default-Deny abschalten, ohne dass der Nutzer
eine einzige Karte sieht. Danach sind alle Writes, Deletes, MCP-Calls und Subtasks
auto-approved. Die MCP-Grenze kennt dieses Risiko und hat `update_settings` explizit auf eine
Deny-Liste gesetzt, mit dem Kommentar, die Agent-Gruppe sei auto-approved. Der Haupt-Loop hat
diesen Filter nicht.

### Die Drift gegenüber ADR-10

ADR-10 hat die Matrix am 2026-02-23 vollständig auditiert und den Gate-Eintritt so
dokumentiert:

```
Is isWriteOperation || web || mcp || mode || subtask?
```

Heute lautet er `isWriteOperation || mcp || subtask || sandbox`. **`web` und `mode` sind aus
dem Gate verschwunden**, `sandbox` ist dazugekommen. Konsequenz: Die Settings-Toggles "Read
operations" und "Web operations" sind wirkungslos, obwohl UI-Text und öffentliche Doku dem
Nutzer zusichern, dass eine ausgeschaltete Kategorie eine Bestätigung erzwingt.
`switch_mode` wird ebenfalls nicht mehr gefragt.

### Die Ursache hinter allen Einzelfällen

Die Frage "hat dieses Tool einen bestätigungspflichtigen Effekt" wird vom Tool selbst
beantwortet und an zwei Stellen redundant gepflegt (drei, wenn man die gedriftete Kopie in
`AgentSidebarView.getToolGroup()` mitzählt). Ein neues Tool ist damit **standardmäßig
harmlos**, bis jemand daran denkt, das Flag zu setzen. Das ist fail-open an genau der Stelle,
an der ADR-05 fail-closed zugesichert hat.

Das ist kein Konzeptfehler, sondern ein Durchsetzungsfehler: Die Approval-Logik ist gut
gebaut, sie wird nur an einer Stelle umgangen, an der eine Deklaration des Tools über sich
selbst als Wahrheit genommen wird.

---

## Entscheidung

Der Effekt eines Tools wird zentral deklariert, und der Gate-Eintritt entfällt.

**1. Eine Quelle der Wahrheit.**
Jedes Tool bekommt eine Effekt-Klasse (`ToolEffect`) in einer zentralen Registry. Die Klasse
ist Pflicht und wird nicht vom Tool selbst gesetzt. `isWriteOperation` bleibt bestehen, aber
nur noch für Checkpoint-Snapshot und Cache-Invalidierung. Für die Approval-Entscheidung ist
es nicht mehr maßgeblich.

**2. Kein Gate-Eintritt.**
`checkApproval` wird für **jeden** Tool-Call aufgerufen. Ob eine Bestätigung nötig ist,
entscheidet ausschließlich `checkApproval` anhand der Effekt-Klasse. Read-Tools bekommen dort
weiterhin `decision: 'auto'`, aber sie durchlaufen die Prüfung, statt an ihr vorbeizulaufen.

**3. Unbekannt gleich fragen.**
Ein Tool ohne Effekt-Klasse wird als CUD behandelt und fragt. Kein Fallback auf eine harmlose
Klasse. Die Beweislast dreht sich: Ein Tool ist bestätigungspflichtig, bis es zentral als
harmlos ausgewiesen ist.

**4. Drift-Test als Vertrag.**
Ein Test iteriert über die `ToolRegistry` und schlägt fehl, sobald ein registriertes Tool
keine Effekt-Klasse hat. Ein zweiter Test pinnt die CUD-Menge: Jedes Tool, das schreibt,
löscht oder Konfiguration ändert, muss in einer bestätigungspflichtigen Klasse liegen. Damit
kann die Drift, die zwischen ADR-10 und heute entstanden ist, nicht erneut unbemerkt
entstehen.

**5. Keine Selbst-Eskalation.**
Tools, die die Approval-Konfiguration selbst verändern (`update_settings` auf `autoApproval.*`,
`apply_preset`), sind immer bestätigungspflichtig und nicht auto-approvierbar. Der bestehende
Guard wird durch Punkt 2 erreichbar und muss dafür nicht umgeschrieben werden.

---

## Alternativen

**A: Nur die fünf Flags korrigieren (`isWriteOperation = true` setzen).**
Verworfen. Behebt die heute bekannten Fälle und lässt die Ursache stehen. Das nächste Tool,
das das Flag vergisst, reißt das Loch wieder auf, und nichts schlägt an. Genau so ist der
heutige Zustand entstanden: ADR-10 hat die Matrix im Februar vollständig auditiert, danach
sind Tools dazugekommen, und `web` plus `mode` sind aus dem Gate gefallen, ohne dass es
jemandem auffiel.

**B: Gate-Eintritt um die fehlenden Gruppen erweitern (`|| 'agent' || 'self-modify' || 'read' ...`).**
Verworfen. Verschiebt die Redundanz nur. Zwei Quellen bleiben zwei Quellen, und die UI hält
bereits eine dritte, gedriftete Kopie. Eine erweiterte Bedingung ist genauso pflegebedürftig
wie die alte.

**C: Allowlist statt Denylist (nur explizit als sicher markierte Tools laufen ohne Bestätigung).**
Das ist inhaltlich die getroffene Entscheidung, nur anders formuliert. Als **separate** Liste
neben `TOOL_GROUPS` verworfen, weil eine zweite Liste erneut driftet. Die Effekt-Klasse trägt
die Allowlist-Semantik in der einen Registry.

---

## Konsequenzen

**Positiv**

- ADR-05 gilt wieder. Die Zusicherung "kein versehentlicher Bypass" ist testbar statt
  behauptet.
- Die beiden toten Guards (AUDIT-006 H-3, M-7) werden erreichbar, ohne umgeschrieben zu
  werden.
- Ein neues Tool ist im Default bestätigungspflichtig. Der häufigste Fehler (Flag vergessen)
  führt künftig zu einer Nachfrage zu viel statt zu einem stillen Write.
- Haftung: Der Default-Deny für CUD ist eine durchgesetzte Eigenschaft der Architektur, nicht
  eine Konvention, an die sich Tool-Autoren halten sollen. Das ist gegenüber Nutzern und im
  Streitfall belegbar, und es trägt die Risiko-Aussage für Pro-Skills mit, weil ein Skill
  keine Tools jenseits dieser Grenze bekommen kann.

**Negativ**

- `checkApproval` läuft künftig auf jedem Tool-Call, auch auf Reads. Der Pfad ist ein
  Settings-Lookup ohne IO, der Overhead ist vernachlässigbar, muss im read-heavy Loop aber
  gemessen werden (Akzeptanzkriterium in FEAT-44-01).
- Die Effekt-Klasse muss für alle rund 63 Tools einmal gesetzt werden. Das ist mechanisch,
  aber es ist die Gelegenheit, die Klassifikation gegen die reale Tool-Menge zu prüfen.
- Bestehende `data.json` mit dormanten Gruppen-Flags (Gruppe an, Master aus) verhalten sich
  nach dem Fix unverändert. Die Kombination bleibt eine Falle für den Always-allow-Button,
  die separat entschärft wird (FIX-44-03).

---

## Implementation Notes

Nicht-normativer Anhang. Die Pfade hier dürfen veralten, ohne dass die Entscheidung oben
ungültig wird.

FEAT-44-01. Kern-Dateien:

- `src/core/tool-execution/ToolExecutionPipeline.ts` (Gate-Eintritt Zeile 598-618, `checkApproval` 902-1035)
- `src/core/tools/toolEffects.ts` (Effekt-Registry, plus `AUTO_APPROVAL_CATEGORY_KEYS` und `DYNAMIC_TOOL_PREFIX`; ursprünglich für `toolMetadata.ts` vorgesehen, siehe Nachtrag)
- `src/core/tools/ToolRegistry.ts` (Drift-Test-Hook)
- `src/core/tools/BaseTool.ts` (`isWriteOperation` auf Checkpoint/Cache-Semantik zurückgestutzt; Zeile 29 war die Selbst-Deklaration aus dem Kontext-Abschnitt)
- `src/mcp/tools/executeVaultOp.ts:46-55` (die Deny-Liste an der MCP-Grenze aus dem Kontext-Abschnitt)

---

## Nachtrag 2026-07-13: Welle A-E (Audit, 48 verifizierte Befunde)

Ein Approval-Vollaudit (6 Dimensionen, 48 adversarial gegenverifizierte Befunde) hat die
Umsetzung von ADR-153 gehärtet. Der Effekt-Kern blieb, drumherum wurden fuenf Klassen von
Lücken geschlossen. Neue Bausteine, die zum Kontrakt gehoeren:

- **Effekt-Registry** liegt als eigenes Modul `src/core/tools/toolEffects.ts` (nicht in
  toolMetadata.ts), weil Pipeline UND Sidebar sie importieren. Dort auch
  `AUTO_APPROVAL_CATEGORY_KEYS` (aus EFFECT_POLICY abgeleitet) und `DYNAMIC_TOOL_PREFIX`.
- **Drift-Klammer:** `autoApprovalConfigDrift.test.ts` erzwingt, dass jeder
  AutoApprovalConfig-Key ein EFFECT_POLICY-Key oder explizit non-gating ist, jeder Policy-Key
  eine reale Config-Spalte trifft, und jedes Preset jeden Gating-Key setzt. Damit kann die in
  diesem Audit gefundene Drift (tote Toggles, Policy-Key ohne Config) strukturell nicht
  wiederkehren.
- **config + self-modify** sind die zwei Effekte, die weder Master-Toggle noch Preset noch der
  Always-allow-Button je erreichen. Das ist die Selbst-Eskalations-Sperre.
- **Eskalationsstufen:** Allow once / Allow for this run (FEAT-44-21, run-scoped Set, über die
  Subtask-Grenze geteilt, dies mit der Task; restore_checkpoint + extract_zip sind ausgenommen)
  / Always allow (klaert beim Master-Flip dormante Flags, FIX-44-03b).
- **Sandbox-Governance (FIX-44-04/22):** die SandboxBridge obliegt jetzt IgnoreService +
  Pre-Write-Checkpoint + Agent-Config-Deny-Zone (`agentFolderGuard.isProtectedAgentConfigPath`,
  geteilt mit IgnoreService). Ein Skript kann sich nicht mehr per settings.json selbst
  freischalten.
- **Skill-Provenance (FIX-44-05):** `source: builtin/pro` wird nicht aus dem SKILL.md-Frontmatter
  vertraut, sondern gegen ein vom BuiltinSkillMaterializer geschriebenes Manifest
  (`SkillProvenanceStore`, Content-Hash gegen Overwrite, ADR-152-Seed für Grandfathering)
  verifiziert. Das ist die Vertrauensgrenze, auf der die Pro-Skill-Monetarisierung steht.
- **Mode-Gate live (FIX-44-29):** der AUDIT-034-M-9-Runtime-Mode-Gate wird jetzt in AgentTask
  gebunden (vorher nur in Tests); custom_*-Skill-Tools sind ausgenommen.

Detail-Traceability: Backlog-Zeile EPIC-44-WELLE-A-E und die FIX-44-22..36 / FEAT-44-21.
