# FEAT-44-02a: Session-Scope für Approval-Grants

## Reasoned exception

101 Zeilen gegen Cap 65 (feature). Diese Feature-Spec entstand vor der DIA-3.6.0-Cap-Kalibrierung und trägt Success-Criteria, NFRs und Architecture-Considerations, die die Architektur-Phase und der Coding-Handoff brauchten. Kürzung würde Nachvollziehbarkeit für den Implementierungsstand verlieren.

> Status/Phase im BACKLOG (Zeile FEAT-44-02, Teil-Lieferung). Epic: EPIC-44.
> Basis: ADR-153, FEAT-44-21 (Run-Scope), FIX-44-39 (aufgelöste Grant-Schlüssel).
> Offen bleibt aus FEAT-44-02: Batch-/Scope-Approval für Mehrdatei-Operationen (Welle F).

## Anforderung

Die Eskalationsleiter bekommt die fehlende Stufe zwischen "diesen Run" und "immer":

```
Allow once < Allow for this run < Allow this session < Always allow
```

"Allow this session": der Grant überlebt einzelne Tasks, stirbt aber beim Plugin-Reload.
Nichts wird persistiert.

## Design

**Speicherort.** In-Memory-Set auf der Plugin-Instanz
(`ObsidianAgentPlugin.sessionApprovedGrants: Set<ApprovalGrantKey>`, Feld-Initialisierung,
nie in data.json). Da jede Pipeline `this.plugin` hält, sehen Parent, Subtasks und
Folge-Tasks automatisch dasselbe Set; die explizite Weitergabe wie bei
`parentRunApprovedEffects` (FEAT-44-21) entfällt für die Session-Stufe.

**Granularität.** Dieselben aufgelösten Grant-Schlüssel wie der Run-Scope nach
FIX-44-39: `plugin-api` wird input-abhängig zu `plugin-api:read`/`plugin-api:write`,
plain Effekte behalten den Klassen-Schlüssel.

**Prüfreihenfolge in `checkApproval`.**

```
alwaysAsk (config/self-modify) -> Run-Grant -> Session-Grant -> read/ui-auto -> Settings -> fragen
```

**Selbst-Eskalations-Sperre.** `config` und `self-modify` sind von der Session-Stufe
ausgenommen: der `alwaysAsk`-Check läuft vor beiden Grant-Lookups, und der
Einfüge-Guard aus FIX-44-39 gilt auch für das Session-Set.

**Blast-Radius-Ausnahmen.** `restore_checkpoint` und `extract_zip` fragen auch bei
Session-Grant erneut (gleiche Liste wie beim Run-Scope, `SCOPE_GRANT_EXEMPT_TOOLS`).

**UI.** Inline-Approval-Karte und Edit-Review-Panel bekommen je einen zusätzlichen
Button nach dem Run-Button (`ui.approval.allowForSession`, `ui.editReview.applyForSession`).
`ApprovalResult` trägt `rememberForSession?: boolean`. i18n: en + alle 8 Packs.

## Akzeptanzkriterien

- Session-Grant aus Task A unterdrückt die Karte für dieselbe Effektklasse in Task B
  (zwei getrennte Pipelines, gleiche Plugin-Instanz).
- Ein plain Apply und ein Run-Grant schreiben NICHT ins Session-Set.
- Session-Grant für `plugin-api:read` deckt keine Write-Calls.
- `config`/`self-modify` bleiben unbedeckt, das Session-Set bleibt bei solchen Karten leer.
- `restore_checkpoint`/`extract_zip` fragen trotz Session-Grant.
- Plugin-Reload leert die Grants (Feld-Initialisierung, kein Persistenzpfad).

## Key Files

- `src/main.ts` (sessionApprovedGrants)
- `src/core/tool-execution/ToolExecutionPipeline.ts` (Session-Lookup + Grant)
- `src/ui/AgentSidebarView.ts`, `src/ui/edit-review/EditReviewPanel.ts`,
  `src/ui/edit-review/EditReviewModal.ts` (Buttons + Meta)
- `src/i18n/locales/en.ts` + `packs/*.json`
- `docs/concepts/governance.md`, `docs/guides/safety-control.md` (Scope-Leiter)
- `src/core/tool-execution/__tests__/sessionScopedApproval.test.ts`

## Review-Nachschärfung (adversarial Review 2026-07-14)

Ein adversarialer Review des Branch-Diffs fand drei Punkte an der Session-Stufe,
alle am 2026-07-14 gefixt:

1. **Sandbox-Session-Grant ohne Confirm (MEDIUM).** Der neue Session-Button wurde
   für jede nicht-alwaysAsk-Effektklasse gerendert, auch für `sandbox`. Ein einziger
   unbestätigter Klick auf einer `evaluate_expression`-Karte schaltete damit ALLE
   agent-geschriebene Code-Ausführung bis zum Plugin-Reload frei, obwohl FIX-44-03b
   den Standing-Grant auf beiden Oberflächen bewusst hinter ein destruktives
   Confirm-Modal legt. Obsidian-Sessions leben in der Praxis tagelang, der
   Session-Grant ist damit funktional nah am Standing-Grant. Fix: neue pure Helper-
   Funktion `scopeGrantNeedsConfirm(permKey, scope)` in `autoApprovalGrant.ts`
   (sandbox verlangt Confirm für `session` und `standing`, nicht für `run`, weil der
   Run-Grant mit dem Task stirbt); Session-Button-Handler zeigt bei sandbox dasselbe
   `confirmModal` mit `ui.approval.sandboxGrantWarning`, Abbruch lässt die Karte
   offen. Der Standing-Pfad (`enableBtn`) nutzt jetzt denselben Helper (eine
   Wahrheitsquelle). TDD: 4 neue Tests in `waveB-approval-hardening.test.ts`
   (RED verifiziert, dann GREEN).

2. **Preview-Gate deckte Run-/Session-Button nicht (LOW).** Das Bulk-Write-Preview-
   Gate (AUDIT-FEAT-14-07 L-5) deaktivierte nur Allow und Always-allow, bis der
   Frontmatter-Operator-Preview die Trefferzahl zeigt. Run- und Session-Button
   blieben klickbar, obwohl sie MEHR gewähren als das einmalige Allow. Fix: alle
   vier Grant-Buttons hängen jetzt am selben Disable/Release-Set (gleicher
   2s-Timeout). UI-only, kein Unit-Test möglich (DOM-Verdrahtung in der View).

3. **Doku übertrieb die Grant-Präzision (LOW).** `safety-control.md` behauptete
   "as precise as the card you approved", `governance.md` "stored under a resolved
   key, not the coarse effect class". Wahr ist das nur für plugin-api (read/write);
   für alle anderen Effekte IST der Grant-Schlüssel die grobe Klasse (ein
   `delete_file`-Session-Grant deckt `move_file`/`create_folder`, eine MCP-Karte
   deckt alle Server). Beide Stellen umformuliert: Grants decken die ganze
   Effektklasse, plugin-api trägt als einzige Verfeinerung read vs. write
   (FIX-44-08-Lehre: eine falsche Zusicherung ist schlimmer als eine fehlende).
