# FEAT-44-02b: Batch-/Scope-Approval für Mehrdatei-Operationen

## Reasoned exception

159 Zeilen gegen Cap 65 (feature). Diese Feature-Spec entstand vor der DIA-3.6.0-Cap-Kalibrierung und trägt Success-Criteria, NFRs und Architecture-Considerations, die die Architektur-Phase und der Coding-Handoff brauchten. Kürzung würde Nachvollziehbarkeit für den Implementierungsstand verlieren.

> Status/Phase im BACKLOG (Zeile FEAT-44-02, Abschluss-Lieferung; deckt zugleich FIX-44-13 Klasse (b)).
> Epic: EPIC-44. Basis: ADR-153, FEAT-44-10 (Diff-Gate), FEAT-44-21/FEAT-44-02a (Scope-Grants),
> FIX-44-44 (diffReviewed/Post-Task-Review), FIX-44-13a (editedPath).
> Implementiert 2026-07-14 auf feature/e44-batch-approval.

## Anforderung

Der Card-Fatigue-Fall aus FEAT-44-02: eine Mehrdatei-Operation bedeutete entweder eine
blinde Namens-Karte (Writes laufen INTERN im Tool: vault_health_check, extract_zip) oder
eine Karte pro Datei. Beides treibt Nutzer zum permanenten Always-allow-Button, also genau
in die Eskalation, die das Approval-System verhindern soll.

Ziel: EINE Approval für die gesamte Operation, mit ehrlichem Inhalt: echte Diffs wo
berechenbar, sonst die geplante Dateiliste als definierter Scope.

## Mechanik

**Contract (`src/core/tools/editPreview.ts`).** Neben `previewEdit` (eine Datei) gibt es
`previewBatch(input): Promise<BatchEditPreview | null>` mit

```
BatchEditPreview = { entries: EditPreview[]; summary: string; scopeOnly?: boolean }
```

Regeln: previewBatch schreibt NIE; null = kein Plan möglich (Fallback previewEdit ->
Karte, nie "keine Approval"); die Entry-Menge MUSS jede Datei abdecken, die execute
anfassen würde; ein Tool mit previewBatch MUSS `context.approvedBatchPaths` honorieren.

**Pipeline (`ToolExecutionPipeline.askOrDeny`).** Batch gewinnt über previewEdit; leerer
Batch zählt wie null. Der Batch geht als VIERTER Parameter an `onApprovalRequired`
(Subtask-Forwarding in AgentTask reicht ihn durch). Rückweg:

- `ApprovalResult.approvedPaths` = nicht geskippte Entry-Pfade. Wird gegen die gezeigten
  Entries saniert und ohne gezeigten Batch komplett verworfen (eine Karte kann kein
  Subset erfinden). Volle Zustimmung vom Gate = Feld fehlt; die Pipeline füllt es dann
  (FIX-44-56) mit der VOLLEN geplanten Entry-Menge auf: der Scope ist zur Gate-Zeit
  gepinnt, ein Tool, das seine Ziele zur execute-Zeit neu selektiert, kann keine Dateien
  schreiben, die die Karte nie gezeigt hat (State-Drift bei offener Karte: Nutzer-Edits,
  Metadata-Cache-Refresh, paralleler Task seit EPIC-41).
- `finalContent` wird bei Batch-Approvals verworfen: das Batch-Gate ist read-only, ein
  Einzeldatei-Write via safeNoteWrite würde execute überspringen und den Rest des
  Batches still fallen lassen.
- `diffReviewed` (FIX-44-44): true nur wenn echte Diffs gezeigt wurden
  (`scopeOnly !== true`). Scope-Karten zählen NICHT als diff-reviewed; das
  Post-Task-Review bleibt dort die Diff-Fläche (onUnreviewedWrite feuert).
- Subset-Transport: `ToolExecutionContext.approvedBatchPaths: ReadonlySet<string>`.

**Diff-Batch-Cap (FIX-44-54).** Die Obergrenze für reviewbare Diff-Batches
(`MAX_BATCH_DIFF_ENTRIES = 100`) lebt als Contract-Konstante in `editPreview.ts` und wird
von der PIPELINE durchgesetzt: ein Diff-Batch über dem Cap wird VOR dem Callback zu
scopeOnly degradiert (Pfade bleiben, before/after werden geleert). Damit ist, was das
Gate anbietet, identisch mit dem, was die Pipeline für `diffReviewed` wertet. Vorher lag
der Cap nur in der UI: die Sidebar degradierte still zur Scope-Karte, die Pipeline
stempelte die Approval trotzdem als diff-reviewed und unterdrückte das Post-Task-Review
für Writes, die niemand gesehen hatte (latent, weil restore_checkpoint bei 50 selbst
degradiert; der nächste Batch-Producer hätte die Lücke real gemacht). Der UI-Check
bleibt als Defence-in-depth und importiert dieselbe Konstante.

**UI (`AgentSidebarView`, `EditReviewPanel/Modal`).**

- Diff-Batches (scopeOnly false, bis 100 Entries) öffnen die EditReviewModal als Gate:
  pro Datei Skip, Inhalt read-only (neue Option `readonlyContent`: Edit-Buttons und
  Textarea entfallen, Skip bleibt). Ergebnis-Mapping pur in
  `src/ui/edit-review/batchApprovalDecision.ts`: discard/dismiss/alles-geskippt ->
  rejected; Teilmenge -> approved + approvedPaths; alles -> approved ohne approvedPaths.
  Scope-Buttons (Run/Session) wie am Einzel-Gate, nicht im Paranoid-Mode.
- Scope-Batches (scopeOnly true, oder Diff-Batch über 100 Entries) bleiben auf der
  Inline-Karte, die jetzt Summary + geplante Dateiliste zeigt: 20 Zeilen sichtbar
  (scrollende Liste, begrenztes DOM), volle Liste als EIN Textknoten unter Details.
  Entscheidung all-or-nothing; approvedPaths entsteht hier nie.

**Performance (E2-Befund beachtet).** Die EditReviewPanel rendert weiterhin nur den Diff
der selektierten Datei; keine neuen Recompute-Pfade. restore_checkpoint liest ab 50
Dateien keine Snapshot-Inhalte mehr (Scope-Liste statt Diffs); die Karten-Liste ist auf
20 DOM-Zeilen gekappt.

## Tool-Abdeckung

| Tool | Form | Planbarkeit |
|---|---|---|
| vault_health_check (fix_backlinks, cleanup, fix_categories) | Scope-Karte | Exakt: `VaultHealthService.planRepairTargets` teilt die Zielauswahl mit den Fix-Methoden (extrahiert: computeMissingBacklinkTargets, evaluateBacklinkCleanup, computeCategoryMismatchFixes); Paritätstests pinnen Plan == berührte Pfade, inkl. abgeleiteter `<Name>-Backlinks.base`-Anlagen. Kein Per-Note-Diff: die exakte Mutation entsteht erst in processFrontMatter zur Schreibzeit, ein simulierter Diff könnte vom Write abweichen. check/refresh/cleanup_edges: null (keine Datei-Writes, Karte bleibt ehrlich). |
| extract_zip | Scope-Karte | Exakt: `extractZip` mit `dryRun` (gleiche Guards, Existenz-Checks und Entry-Sammlung wie der echte Lauf, null Writes); Invariantentest Preview-Menge == real geschriebene Menge. isNew vs. Overwrite via `overwrittenFiles`. Honoriert approvedBatchPaths über `entryFilter` (gefilterte Entries werden als skipped gemeldet). |
| restore_checkpoint | Diff-Review | Exakt: Ist-Inhalt vs. `getSnapshotContent` pro filesChanged-Datei, Lösch-Entry pro newFiles-Datei. Subset läuft bis in den Restore: `GitCheckpointService.restore(cp, pathFilter)` filtert BEIDE Schleifen (restore + trash), Pre-Restore-Snapshot ebenfalls gefiltert. Degradiert zu Scope-Liste bei unlesbarem Blob (sonst würde der Batch den Blast-Radius unterschlagen) oder > 50 Dateien. Bleibt in SCOPE_GRANT_EXEMPT_TOOLS: jeder Aufruf fragt weiter. |
| ingest_document | Scope-Karte | Ein Entry (output_path, isNew) + Quelle im Summary. Bewusst KEIN Inhalts-Diff: die komponierte Note ist regelmäßig sechsstellig groß (Zweck des Tools: Output-Token-Limits umgehen), und doppeltes Parsen eines 100-MB-Dokuments würde das Gate blockieren. |
| ingest_deep | Scope-Karte (nur source-only) | Source-Note + Cluster-MOC-Seite, wenn sie existiert UND den obsilo-Auto-Block trägt (spiegelt die execute-Vorbedingung). |

**Dokumentierte Grenzen (bewusst Karte statt erzwungener Scope):**

- ingest_deep mit `output_mode != source-only`: Zettel-/Summary-Dateien werden von der
  DeepIngestPipeline WÄHREND des Laufs benannt; eine Scope-Karte, die Writes unterschlägt,
  wäre schlechter als die Namens-Karte. previewBatch liefert null.
- ingest_deep auf PDF mit `pdfStrategy=markdown-mirror`: der Mirror-Dateiname entsteht
  zur Laufzeit; null.
- ingest_document/ingest_deep ignorieren die volle approvedBatchPaths-Menge (all-or-nothing,
  kein Re-Select zur execute-Zeit im relevanten Umfang); der verbleibende State-Drift dort
  ist die dokumentierte Klasse-(c)-Grenze.

**Scope-Pinning vault_health_check (FIX-44-56, ersetzt die frühere Grenze).** Die drei
Fix-Methoden (`fixMissingBacklinks`, `cleanupInvalidBacklinks`, `fixCategoryMismatches`)
haben jetzt den in der Spec antizipierten optionalen `targetFilter: ReadonlySet<string>`.
Das Tool reicht `context.approvedBatchPaths` (seit FIX-44-56 auch bei voller Zustimmung
die geplante Menge) als Filter durch: Ziele außerhalb des approbierten Plans werden
übersprungen, ebenso ein Ziel, dessen Branch-Entscheidung zur execute-Zeit auf eine
NICHT geplante `<Name>-Backlinks.base`-Anlage gedriftet ist. Die Reparatur schreibt
beweisbar nur, was die Karte gezeigt hat. Das Repair-Modal (eigene Consent-Fläche) ruft
ohne Filter auf und behält die volle Selektion.

**Scope-Grant-Exemption (FIX-44-55).** Die Repair-Actions (`fix_backlinks`, `cleanup`,
`fix_categories`) sind input-konditional von Run-/Session-Grants ausgenommen (analog
plugin-api read/write): ein gebankter vault-change-Grant (z. B. aus einer
Ordner-Anlage) approvte die Massen-Reparatur vorher in checkApproval, previewBatch lief
nie und die Scope-Karte erschien nie. Jetzt fragt jede Massen-Reparatur mit eigener
Scope-Karte nach; das read-only `check` bleibt grant-gedeckt. Blast-Radius-Parität mit
restore_checkpoint/extract_zip (SCOPE_GRANT_EXEMPT_TOOLS).

## Akzeptanzkriterien (alle per Test gepinnt)

- Batch erreicht `onApprovalRequired` als 4. Argument, previewEdit wird bei vorhandenem
  Batch nicht konsultiert; null/leer -> Fallback (batchApproval.test.ts).
- Ablehnen des Batch-Gates verhindert execute; approvedPaths wird saniert und landet als
  Set in `context.approvedBatchPaths`; finalContent aus Batch-Approvals wird verworfen.
- Diff-Batch approved -> kein onUnreviewedWrite; Scope-Batch approved -> onUnreviewedWrite.
- rememberForRun aus dem Batch-Gate bankt den Grant wie am Einzel-Gate.
- Paritätstests: planRepairTargets == von den Fix-Methoden berührte Pfade
  (VaultHealthService.planRepair.test.ts); extractZip-Preview == real geschriebene Dateien
  (extractZipPreviewGate.test.ts); restore-pathFilter filtert restore UND trash
  (GitCheckpointService.test.ts, restoreCheckpointPreviewGate.test.ts).
- Panel readonlyContent: keine Edit-Buttons/Textarea, Skip bleibt, Decisions tragen
  unveränderten Inhalt (EditReviewPanel.test.ts).
- decideBatchApproval-Mapping (batchApprovalDecision.test.ts).
- i18n: 11 neue Keys in en + 8 Packs, Paritäts- und Stil-Gates grün.
- FIX-44-54: Diff-Batch über dem Cap erreicht den Callback als scopeOnly (Inhalte geleert),
  zählt NICHT als diff-reviewed (onUnreviewedWrite feuert); Batch AM Cap behält Diffs und
  zählt (batchApproval.test.ts).
- FIX-44-55: Run- und Session-Grant für vault-change decken `check`, aber keine der drei
  Repair-Actions (runScopedApproval.test.ts, sessionScopedApproval.test.ts,
  batchApproval.test.ts).
- FIX-44-56: volle Batch-Zustimmung liefert die GANZE geplante Menge als
  approvedBatchPaths (batchApproval.test.ts); targetFilter pinnt die drei Fix-Methoden
  gegen State-Drift inkl. ungeplanter Base-Anlage, ohne Filter volle Selektion
  (VaultHealthService.planRepair.test.ts); execute reicht approvedBatchPaths als Filter
  durch (vaultHealthPreviewGate.test.ts).

## Key Files

- `src/core/tools/editPreview.ts` (BatchEditPreview, BatchEditPreviewProvider, hasBatchEditPreview)
- `src/core/tool-execution/ToolExecutionPipeline.ts` (askOrDeny Batch-Zweig, approvedPaths-Sanitisierung, diffReviewed, Kontext-Threading)
- `src/core/tools/types.ts` (ToolExecutionContext.approvedBatchPaths)
- `src/core/AgentTask.ts` (Subtask-Forwarding, 4. Parameter)
- `src/core/utils/extractZip.ts` (dryRun, targetRoot, overwrittenFiles, entryFilter)
- `src/core/tools/vault/ExtractZipTool.ts`, `VaultHealthCheckTool.ts`, `RestoreCheckpointTool.ts`, `IngestDocumentTool.ts`, `IngestDeepTool.ts` (previewBatch)
- `src/core/knowledge/VaultHealthService.ts` (planRepairTargets + geteilte Zielauswahl)
- `src/core/checkpoints/GitCheckpointService.ts` (restore pathFilter)
- `src/ui/edit-review/EditReviewPanel.ts` / `EditReviewModal.ts` (readonlyContent)
- `src/ui/edit-review/batchApprovalDecision.ts` (pures Ergebnis-Mapping)
- `src/ui/AgentSidebarView.ts` (showBatchEditApprovalGate, Scope-Block auf der Karte)
- `docs/concepts/governance.md` (Abschnitt "Batch and scope approval")
