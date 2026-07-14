# FEAT-44-02a: Session-Scope fuer Approval-Grants

> Status/Phase im BACKLOG (Zeile FEAT-44-02, Teil-Lieferung). Epic: EPIC-44.
> Basis: ADR-153, FEAT-44-21 (Run-Scope), FIX-44-39 (aufgeloeste Grant-Schluessel).
> Offen bleibt aus FEAT-44-02: Batch-/Scope-Approval fuer Mehrdatei-Operationen (Welle F).

## Anforderung

Die Eskalationsleiter bekommt die fehlende Stufe zwischen "diesen Run" und "immer":

```
Allow once < Allow for this run < Allow this session < Always allow
```

"Allow this session": der Grant ueberlebt einzelne Tasks, stirbt aber beim Plugin-Reload.
Nichts wird persistiert.

## Design

**Speicherort.** In-Memory-Set auf der Plugin-Instanz
(`ObsidianAgentPlugin.sessionApprovedGrants: Set<ApprovalGrantKey>`, Feld-Initialisierung,
nie in data.json). Da jede Pipeline `this.plugin` haelt, sehen Parent, Subtasks und
Folge-Tasks automatisch dasselbe Set; die explizite Weitergabe wie bei
`parentRunApprovedEffects` (FEAT-44-21) entfaellt fuer die Session-Stufe.

**Granularitaet.** Dieselben aufgeloesten Grant-Schluessel wie der Run-Scope nach
FIX-44-39: `plugin-api` wird input-abhaengig zu `plugin-api:read`/`plugin-api:write`,
plain Effekte behalten den Klassen-Schluessel.

**Pruefreihenfolge in `checkApproval`.**

```
alwaysAsk (config/self-modify) -> Run-Grant -> Session-Grant -> read/ui-auto -> Settings -> fragen
```

**Selbst-Eskalations-Sperre.** `config` und `self-modify` sind von der Session-Stufe
ausgenommen: der `alwaysAsk`-Check laeuft vor beiden Grant-Lookups, und der
Einfuege-Guard aus FIX-44-39 gilt auch fuer das Session-Set.

**Blast-Radius-Ausnahmen.** `restore_checkpoint` und `extract_zip` fragen auch bei
Session-Grant erneut (gleiche Liste wie beim Run-Scope, `SCOPE_GRANT_EXEMPT_TOOLS`).

**UI.** Inline-Approval-Karte und Edit-Review-Panel bekommen je einen zusaetzlichen
Button nach dem Run-Button (`ui.approval.allowForSession`, `ui.editReview.applyForSession`).
`ApprovalResult` traegt `rememberForSession?: boolean`. i18n: en + alle 8 Packs.

## Akzeptanzkriterien

- Session-Grant aus Task A unterdrueckt die Karte fuer dieselbe Effektklasse in Task B
  (zwei getrennte Pipelines, gleiche Plugin-Instanz).
- Ein plain Apply und ein Run-Grant schreiben NICHT ins Session-Set.
- Session-Grant fuer `plugin-api:read` deckt keine Write-Calls.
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
