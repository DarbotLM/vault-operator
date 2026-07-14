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

### Review-Nachbesserung (2026-07-14)

Das adversariale Review fand eine Regression im Mixed-Task-Fall: endete ein Turn ohne Assistant-Text (Agent schreibt Dateien und stellt direkt eine Frage), wurde `turnCheckpoints` am askQuestion-Turnwechsel trotzdem unconditional zurückgesetzt, die Marker also nie persistiert. Hatte irgendeine ANDERE Message desselben Tasks Marker persistiert, schloss `persistedTasks` den Task vom Legacy-Anker aus: die Marker des textlosen Turns erschienen nach Reload NIRGENDS, obwohl das Shadow-Repo die Commits noch hatte (vor dem Fix zeigte der Legacy-Pfad sie an der letzten Bubble). Zwei Gegenmaßnahmen:

1. **Persist-Seite:** der Reset von `turnCheckpoints` liegt jetzt im `if (accumulatedText)`-Block; ohne Text reiten die Marker zum nächsten `uiMessages.push` mit (Reload rendert sie dann an der nächsten Bubble statt gar nicht).
2. **Read-Seite (Orphan-Fallback):** `planCheckpointMarkerRehydration` hängt Repo-Checkpoints eines persistierenden Tasks, die KEIN persistierter Marker referenziert, LIVE an die letzte Bubble des Tasks. Deckt auch den onComplete-Fall ohne Text und bereits gespeicherte Konversationen ab; nutzt nur die ohnehin gecachten Loads.

Nebenbei (Review-Fund): `renderExpiredCheckpointMarker` und `renderCheckpointMarker` formatierten die Zeit mit hartkodiertem `'de-DE'`; beide nutzen jetzt die locale-neutrale Form `toLocaleTimeString([], ...)` wie alle übrigen Timestamps der Datei (EPIC-42, 9-Locale-UI).

## Grenzen (bewusst)

- Marker eines textlosen Turns persistieren erst mit dem nächsten Push und rendern nach Reload an dieser (nächsten) Bubble; endet der Task komplett ohne Text, greift nur der Orphan-Fallback (letzte Bubble, solange das Shadow-Repo die Commits kennt).
- Expired-Marker bieten keine Aktionen an: der Snapshot ist wirklich weg (Git-Objekte nach Ref-Prune unerreichbar), ein deaktivierter Button wäre die ehrliche Darstellung, ein aktiver eine Lüge.

## Akzeptanzkriterien

- [x] Nach Reload einer Konversation mit persistierten Markern erscheinen die Marker an ihrer Message mit funktionierenden Diff/Undo/Undo-from-here-Buttons (verifizierte Live-CheckpointInfo aus dem Shadow-Repo).
- [x] Liefert das Shadow-Repo den Commit nicht mehr, erscheint der Marker gedimmt mit Tooltip statt gar nicht.
- [x] Alt-Konversationen (ohne checkpoints-Feld) verhalten sich wie bisher.
- [x] Neuer i18n-Key in en.ts und allen 8 Packs.

## Tests

`src/ui/__tests__/checkpointMarkerRehydration.test.ts` (TDD): Serialisierung, Live-Plan, Expired bei Prune/Fehler, Legacy-Anker, Loader-Caching, Messages ohne taskId; seit 2026-07-14 zusätzlich der Orphan-Fallback (Mixed-Task, Anhängen nach persistierten Markern, kein Doppel-Load, Koexistenz mit Expired).

## Key Files

- `src/core/history/ConversationStore.ts` (UiMessage.checkpoints + PersistedCheckpointMarker)
- `src/ui/checkpointMarkerRehydration.ts` (neu)
- `src/ui/AgentSidebarView.ts` (turnCheckpoints, rehydrateCheckpointMarkers, renderExpiredCheckpointMarker)
- `styles.css` (.checkpoint-marker-expired)
