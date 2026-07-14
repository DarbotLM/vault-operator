# FIX-44-12: Checkpoint-Marker in die Konversations-History persistieren und live rehydrieren

**Status:** Built (2026-07-14)
**Prio:** P1 (per Root-Cause-Korrektur 2026-07-13 ein kleines Feature, kein Bugfix)
**Quelle:** User-Fund 2026-07-12, Root-Cause-Korrektur 2026-07-13, bestätigt im adversarialen Review 2026-07-14
**Refs:** EPIC-44, FIX-01-07-02, REF-07 (REF_RETENTION_DAYS)

## Problem

Checkpoint-Marker im Chat verlieren nach einem Reload ihre Action-Buttons (Diff, Undo, Undo-from-here), weil Marker-Daten NIE in die Konversations-History persistiert wurden:

- Marker werden beim Streamen als Geschwister des `agent-steps-block` in `toolsEl` gerendert; `UiMessage.toolStepsHtml` snapshottet nur `stepsBlockEl.outerHTML` und enthält sie daher nicht (die alte "tote Marker-Spans"-Hypothese in FIX-01-07-02-Kommentaren war falsch).
- `rehydrateCheckpointMarkers` (AgentSidebarView.ts) rekonstruierte rein aus dem Shadow-Repo (`loadCheckpointsForTask`) und ankerte ALLE Checkpoints eines Tasks pauschal an der letzten Assistant-Message. Lieferte das Repo nichts (geprunte Refs nach REF_RETENTION_DAYS = 30 Tagen, gelöschtes Shadow-Repo, Init-Fehler), verschwanden die Marker kommentarlos.

## Fix

1. **Persistenz:** `UiMessage.checkpoints?: PersistedCheckpointMarker[]` (taskId, commitOid, timestamp, filesChanged, newFiles). Der Sidebar-Stream sammelt `onCheckpoint`-Events pro Turn (`turnCheckpoints`) und schreibt sie in beide `uiMessages.push`-Sites (askQuestion-Turnwechsel und onComplete); Reset mit dem übrigen Per-Turn-State. `toolName`/`skipped` werden bewusst nicht persistiert (wie beim Commit-Message-Roundtrip in loadCheckpointsForTask).
2. **Planungs-Modul:** `src/ui/checkpointMarkerRehydration.ts` (pur, getestet) entscheidet pro Message, was gerendert wird:
   - Message mit persistierten Markern: jeden Marker gegen das Shadow-Repo verifizieren (ein `loadCheckpointsForTask` pro Task, gecacht). Treffer nach commitOid: LIVE-Marker (voll funktionale Buttons über das bestehende `renderCheckpointMarker`). Kein Treffer, leere Liste oder Loader-Fehler: EXPIRED-Marker statt stillem Drop.
   - Legacy-Message (taskId, aber kein checkpoints-Feld, vor diesem Fix gespeichert): bisheriges FIX-01-07-02-Verhalten, alle geladenen Checkpoints an der letzten Message des Tasks.
3. **Expired-Rendering:** `renderExpiredCheckpointMarker` zeigt Icon + Label (Dateien, Zeit) aus den persistierten Daten, gedimmt (`checkpoint-marker-expired`), ohne Action-Buttons, mit i18n-Tooltip (`ui.checkpoint.snapshotExpired`) statt den Marker stillschweigend wegzulassen.
4. **Tote Pfade:** die Kommentare der "tote Marker-Spans aus toolStepsHtml"-Hypothese korrigiert; der `.checkpoint-marker`-Strip bleibt als Schutz gegen Doppel-Render bei wiederholtem Rehydrieren.

## Grenzen (bewusst)

- Turns ohne Assistant-Text pushen keine UiMessage (Bestandsverhalten); deren Marker sind weiterhin nur über den Legacy-Pfad rekonstruierbar, solange das Shadow-Repo sie kennt.
- Expired-Marker bieten keine Aktionen an: der Snapshot ist wirklich weg (Git-Objekte nach Ref-Prune unerreichbar), ein deaktivierter Button wäre die ehrliche Darstellung, ein aktiver eine Lüge.

## Akzeptanzkriterien

- [x] Nach Reload einer Konversation mit persistierten Markern erscheinen die Marker an ihrer Message mit funktionierenden Diff/Undo/Undo-from-here-Buttons (verifizierte Live-CheckpointInfo aus dem Shadow-Repo).
- [x] Liefert das Shadow-Repo den Commit nicht mehr, erscheint der Marker gedimmt mit Tooltip statt gar nicht.
- [x] Alt-Konversationen (ohne checkpoints-Feld) verhalten sich wie bisher.
- [x] Neuer i18n-Key in en.ts und allen 8 Packs.

## Tests

`src/ui/__tests__/checkpointMarkerRehydration.test.ts` (TDD): Serialisierung, Live-Plan, Expired bei Prune/Fehler, Legacy-Anker, Loader-Caching, Messages ohne taskId.

## Key Files

- `src/core/history/ConversationStore.ts` (UiMessage.checkpoints + PersistedCheckpointMarker)
- `src/ui/checkpointMarkerRehydration.ts` (neu)
- `src/ui/AgentSidebarView.ts` (turnCheckpoints, rehydrateCheckpointMarkers, renderExpiredCheckpointMarker)
- `styles.css` (.checkpoint-marker-expired)
