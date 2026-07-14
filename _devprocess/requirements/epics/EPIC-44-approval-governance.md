# Epic: Approval-Governance und Default-Deny für CUD

## Reasoned exception

175 Zeilen gegen Cap 40 (epic). Dieses Epic entstand vor der DIA-3.6.0-Cap-Kalibrierung und bündelt Feature-Liste, Wellenplanung und Kontext für ein mehrwöchiges Vorhaben. Kürzung würde die Wellenplanung-Nachvollziehbarkeit verlieren.

> **Epic ID**: EPIC-44
> **Phase**: B
> **Created**: 2026-07-11
> **Source**: Approval-Vollanalyse 2026-07-11 (6 Mapping-Dimensionen, 35 Befunde adversarial gegenverifiziert), User-Anforderung Haftungsreduktion

## Beschreibung

Jede CUD-Aktion des Agenten (Create, Update, Delete an Vault, Dateisystem oder Konfiguration)
muss im Default vom Nutzer bestätigt werden. Der Nutzer kann pro Kategorie eskalieren, und
zwar auf "einmal erlauben", "in dieser Session erlauben" oder "immer erlauben", sowohl in den
Settings als auch direkt in der Approval-Karte. Der Default bleibt in jedem Fall Bestätigung.

Ziel ist nicht nur Nutzersicherheit, sondern die technische Absicherung der Anbieterposition:
Das Risiko, dass der Agent, ein Tool oder ein (auch kostenpflichtiges) Pro-Skill Schaden am
Vault oder Dateisystem anrichtet, soll technisch minimiert und nicht nur vertraglich
ausgeschlossen sein. Die Maßnahmen müssen dafür nachvollziehbar dokumentiert sein.

## Ausgangslage

Das Approval-System existiert und ist im Default korrekt fail-closed konfiguriert
(`autoApproval.enabled = false`, alle Write-Kategorien false). Die Entscheidungslogik in
`ToolExecutionPipeline.checkApproval` ist vollständig. Sie wird an einer Stelle umgangen.

**Kernbefund:** Der Gate-Eintritt (`ToolExecutionPipeline.ts:599`) lässt nur Tools zur Prüfung
zu, die sich selbst per `isWriteOperation = true` als Write deklarieren, plus drei Gruppen.
Fünf Tools mit echten Seiteneffekten deklarieren `false` und laufen an der Prüfung vorbei,
unter jeder Einstellung. Darunter `update_settings`, mit dem der Agent sein eigenes
Default-Deny per `apply_preset permissive` ohne eine einzige Bestätigung abschalten kann.
Zwei bereits geschriebene Schutz-Guards (AUDIT-006 H-3, M-7) sind dadurch toter Code.

Details und Entscheidung: ADR-153. Vollständige Befundliste unten.

## Zielmodell

| Stufe | Bedeutung | Persistenz | Heute |
|-------|-----------|-----------|-------|
| Ask (Default) | Jede CUD-Aktion zeigt eine Karte | Default für alle CUD-Kategorien | vorhanden, aber umgehbar |
| Einmal erlauben | Genau dieser eine Call | keine | vorhanden |
| In dieser Session erlauben | Kategorie bis Session-Ende | in-memory, fällt bei Reload | **fehlt komplett** |
| Immer erlauben | Kategorie dauerhaft | data.json | vorhanden, aber flippt still den Master-Schalter mit |

Invarianten, die nach EPIC-44 gelten müssen:

1. Kein CUD-Tool erreicht `tool.execute()` ohne Approval-Entscheidung.
2. Ein neu registriertes Tool ohne Effekt-Klasse ist bestätigungspflichtig, nicht harmlos.
3. Der Agent kann seine eigene Approval-Konfiguration nicht ohne Bestätigung verändern.
4. Was die UI und die Doku dem Nutzer zusichern, gilt auch im Code.

## Feature Scope

### Welle 1 (P0/P1, Durchsetzung)

| ID | Name | Priorität |
|----|------|-----------|
| FEAT-44-01 | Effekt-basiertes Approval-Gate: Gate-Eintritt entfällt, Effekt zentral deklariert, Drift-Test (ADR-153). Schließt die 5 bestätigten Bypässe. | P0 |
| FEAT-44-02 | Eskalationsstufen inkl. Session-Scope ("in dieser Session erlauben") | P1 |
| FIX-44-03 | UI-Approval-Karte: gedriftete Gruppen-Kopie, Always-allow flippt Master, tote Toggles | P1 |
| FIX-44-08 | Doku: Permissions-Modell schreiben, falsche Zusicherungen korrigieren | P1 |

### Welle 2 (P1/P2, Blast-Radius)

| ID | Name | Priorität |
|----|------|-----------|
| FIX-44-04 | Sandbox- und Skill-Bridge-Writes unter Governance (Checkpoint, IgnoreService, Write-Disclosure) | P1 |
| FIX-44-05 | `source: pro` ist per Frontmatter fälschbar (Vertrauensgrenze der Pro-Skills) | P1 |
| FIX-44-06 | `call_plugin_api`: Namens-Regex promoviert mutierende Methoden als Read | P2 |
| FEAT-44-07 | Kill-Switch: Ein-Klick-Rückbau auf Default-Deny | P2 |

## Befunde (alle adversarial gegenverifiziert)

### A. Tools, die das Gate nie erreichen (CONFIRMED, unter Default)

| Tool | isWriteOperation | Effekt | Item |
|------|-----------------|--------|------|
| `update_settings` | false | Setzt `autoApproval.*` inkl. Master, `apply_preset permissive`, kann `enableCheckpoints` abschalten | FEAT-44-01 |
| `update_soul` | false | Persistente Fakten in jeden künftigen System-Prompt (persistente Prompt-Injection) | FEAT-44-01 |
| `manage_mcp_server` | false | MCP-Server add/update/remove plus sofortiger Connect; `update` ohne Built-in-Guard | FEAT-44-01 |
| `mark_for_memory` | false | Erzwingt Memory-Extraktion ins Langzeitgedächtnis | FEAT-44-01 |
| `get_daily_note` | false | `create = true` legt Ordner und Notiz an (Kommentar: "may create, handled inline") | FEAT-44-01 |

Folge: Die Guards AUDIT-006 H-3 (`ToolExecutionPipeline.ts:917-931`) und M-7
(`:965-973`) liegen innerhalb von `checkApproval` und sind unerreichbar.

### B. Drift gegenüber ADR-10

ADR-10 dokumentierte den Gate-Eintritt als `isWriteOperation || web || mcp || mode || subtask`.
Heute: `isWriteOperation || mcp || subtask || sandbox`. `web` und `mode` sind gefallen. Die
Toggles "Read operations" und "Web operations" sind damit wirkungslos, obwohl UI-Text und Doku
Bestätigung zusichern. `switch_mode` fragt nicht mehr. (FEAT-44-01 für die Mechanik,
FIX-44-03 für die toten Toggles.)

### C. Eskalations-UX

- **Session-Stufe fehlt komplett.** `ApprovalResult.decision` kennt nur `auto | approved |
  rejected`. Es gibt keinen Session-Scope für CUD. (FEAT-44-02)
- **"Always allow" flippt den Master-Schalter mit** (`AgentSidebarView.ts:5310-5319`), ohne
  Confirm, und armt damit alle Flags, die früher gesetzt und durch den Master stillgelegt
  wurden. Derselbe Sandbox-Flag verlangt im Settings-Tab ein Confirm-Modal. (FIX-44-03)
- **Zweite, gedriftete Gruppen-Map in der UI** (`AgentSidebarView.ts:5470-5485`) defaultet
  unbekannte Tools auf `note-edit`. "Always allow" auf einer `restore_checkpoint`-Karte
  persistiert `autoApproval.noteEdits`, also eine andere Berechtigung als die angezeigte, und
  unterdrückt den nächsten Prompt für das geklickte Tool nicht einmal. (FIX-44-03)
- **Keine Scope-Approval für Batches.** 100 Datei-Edits sind 100 Karten. Der Weg des
  geringsten Widerstands aus der Card-Fatigue ist der permanente Enable-Button. (FEAT-44-02)
- **`showMenuInChat`** verspricht in den Settings eine Quick-Toggle-Leiste über dem
  Chat-Input. Kein Code rendert sie. Phantom-Feature aus Kilo Code. (FIX-44-03)

### D. Blast-Radius nach einer Bestätigung

- **Sandbox-Approval ist ein Blankoscheck.** Nach einer Bestätigung von
  `evaluate_expression` oder `run_skill_script` kann das Skript über die `SandboxBridge` bis
  zu 10 Vault-Writes pro Minute ausführen, die weder Approval noch Checkpoint noch
  `IgnoreService` sehen. Geschützte Pfade, die `write_file` verweigern würde, sind aus der
  Bridge beschreibbar. Die Karte sagt "run a script to process data in your vault", nicht
  "autorisiere N Schreibvorgänge". (FIX-44-04)
- **Skill-Code-Module deklarieren ihre Approval-Klasse selbst.** Der Loader parst
  `isWriteOperation` aus dem Skill-Quelltext, Default `false`. Ein Skill mit Code-Modul, das
  das Feld weglässt, bekommt ein Tool ohne jedes Gate mit voller Bridge. (FEAT-44-01 setzt
  den Default auf CUD, FIX-44-04 härtet die Bridge.)
- **`source: pro` ist frei fälschbar.** `resolveSkillSource` liest den Wert wörtlich aus dem
  SKILL.md-Frontmatter. Ein importiertes Skill mit `source: pro` überspringt den
  Imported-Skill-Prompt, behält seine `allowedTools` ungeklemmt und verliert die
  Provenance-Kennzeichnung. Trifft genau die Vertrauensgrenze des Pro-Skill-Geschäfts.
  (FIX-44-05, deckt sich mit dem offenen MEDIUM aus AUDIT 2026-07-10.)
- **`call_plugin_api`-Promotion per Namens-Heuristik.** Nach 3 Approvals wird eine
  Tier-2-Methode dauerhaft freigeschaltet; ob sie Read oder Write ist, entscheidet ein
  Präfix-Regex. Eine mutierende Fremd-Plugin-Methode namens `queryDelete` oder
  `getAndReplaceAll` gilt als Read. (FIX-44-06)

### E. Kein Rückweg

Es gibt keinen Kill-Switch und keinen Ein-Klick-Rückbau einer permissiven Konfiguration. Stop
bricht den laufenden Task ab, setzt aber keine Berechtigungen zurück. (FEAT-44-07)

### F. Dokumentation

Der Kern stimmt (README, `docs/concepts/governance.md`, `docs/guides/safety-control.md`
beschreiben Default-Deny korrekt). Darunter:

- `docs/reference/settings.md` dokumentiert ein **falsches Modell** mit sieben Kategorien, die
  es nicht gibt, und behauptet "Read: Off" (real: default an).
- `docs/concepts/governance.md:59` behauptet, die Sandbox habe "keinen Auto-Approve-Toggle".
  Sie hat einen (hinter Confirm-Modal).
- Docs **und** der Settings-UI-Text versprechen eine dynamische Warnung bei Web plus Write.
  Der i18n-Key existiert, gerendert wird er nirgends.
- **`REVIEWER_NOTES.md`**, das öffentliche Sicherheitsdokument, beschreibt noch die
  Node-vm-Sandbox als aktives Backend. Die wurde bei SBX-1 am 2026-07-05 entfernt, weil sie zu
  Host-RCE ausbrechbar war. Ein Reviewer bewertet dort eine Architektur, die es nicht mehr
  gibt.
- Dass `update_settings` und `manage_mcp_server` immer auto-approved sind, steht nirgends.

Für den Haftungszweck ist F die gefährlichste Kategorie: Eine falsche Zusicherung ist
belastender als eine fehlende. (FIX-44-08)

## Abgrenzung

**Nicht im Scope:**

- Signierte Skills mit echter Kryptografie und License-Server. FIX-44-05 schließt die
  Spoofing-Lücke strukturell (Trust nur für materialisierte Bundle-Skills), die
  Signatur-Infrastruktur bleibt der Monetarisierungs-Welle vorbehalten.
- Die Sandbox-Architektur selbst (iframe auf allen Plattformen seit SBX-1). FIX-44-04 hängt
  die Bridge an die Governance, ersetzt sie nicht.
- Mode-System und Tool-Verfügbarkeit pro Mode. Das ist eine andere Taxonomie
  (`ToolGroup` in settings.ts) und bleibt unberührt.

## Verhältnis zu bestehenden Epics

| Epic | Fokus | Verhältnis |
|------|-------|------------|
| EPIC-28 (Plugin-Hardening) | Store-Compliance | Berührt sich nicht. |
| EPIC-41 (Agent-Loop-Hardening) | Robustheit des Loops, Approval-Timeout (IMP-41-01-02) | Released. EPIC-44 baut auf dem Timeout auf, ändert ihn nicht. |
| EPIC-31 (Skills-Marketplace) | Skill-Verteilung | FIX-44-05 liefert die Vertrauensgrenze, auf der die Monetarisierung aufsetzt. |
