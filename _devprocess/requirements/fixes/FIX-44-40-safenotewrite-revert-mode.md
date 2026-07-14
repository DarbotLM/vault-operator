# FIX-44-40 + FIX-44-49: safeNoteWrite Revert-Modus und Konsolidierung von applyReviewDecisions

**Status:** Built (2026-07-14)
**Prio:** P2 (beide)
**Quelle:** Adversariales Multi-Agent-Review 2026-07-14 (FIX-44-40 CONFIRMED, FIX-44-49 PLAUSIBLE, gegen den Code verifiziert)
**Refs:** EPIC-44, FIX-44-16, FIX-44-19, FIX-01-07-04

## FIX-44-40: Forward-Guards blockieren legitime Reverts

### Problem

`revertReviewedFiles` (postTaskReviewIO.ts:181) schreibt den Vorher-Zustand über `safeNoteWrite`, dessen Guards für VORWÄRTS-Writes gebaut sind:

- **P0-Empty-Guard** (safeNoteWrite.ts:52): verweigert leeren Content über nicht-leerem Ist-Zustand. Eine Datei, die VOR dem Task leer war, kann damit nie revertiert werden.
- **checkFrontmatterIntegrity** (safeNoteWrite.ts:57): verweigert unterminiertes Frontmatter. Ein Vorher-Zustand, dessen Frontmatter schon vor dem Task kaputt war, kann damit nie revertiert werden.

Das Revert-Ziel ist der bekannt-echte Pre-Task-Snapshot aus dem Checkpoint. In dieser Richtung sind die Guards falsch: sie bewerten den historischen Ist-Zustand, als wäre er ein neuer Vorschlag.

### Fix

`safeNoteWrite` bekommt einen expliziten Options-Parameter `{ mode?: 'forward' | 'revert' }` (Default `'forward'`, alle Bestandsaufrufer unverändert):

- **`revert`** überspringt NUR den Empty-Guard und den Frontmatter-Integritäts-Guard.
- **Unverändert aktiv in beiden Modi:** Pfad-Validierung am Sink (AUDIT-034 M-1), TFile-vs-Adapter-Auflösung über `getAbstractFileByPath` (FIX-44-19), `ensureParentFolder`, atomarer Adapter-Write, Editor-Buffer-Refresh (FIX-01-07-03).

Einziger Aufrufer mit `mode: 'revert'` ist der Revert-Pfad `revertReviewedFiles`. Begründung steht als Code-Kommentar an der Options-Definition.

Zusätzlich trägt `SafeWriteOutcome` im Fehlerfall einen `guard`-Diskriminator (`'invalid-path' | 'empty-overwrite' | 'frontmatter-integrity'`), damit Aufrufer Guard-Ablehnungen von IO-Fehlern unterscheiden können (gebraucht von FIX-44-49 für die guarded/failed-Klassifikation).

## FIX-44-49: applyReviewDecisions dupliziert den gehärteten Write-Stack

### Problem

`applyReviewDecisions` (postTaskReviewIO.ts:99) hielt eine zweite Kopie der Write-Logik statt `safeNoteWrite` zu rufen:

- `getFileByPath`-Auflösung: liefert für Dot-Pfad-Dateien null, der Write fiel auf den rohen `atomicAdapterWrite` durch, ohne Editor-Buffer-Push. Exakt das Muster, das FIX-44-19 aus `safeNoteWrite` entfernt hat, lebte hier weiter.
- Kein `ensureParentFolder`.
- Jede künftige Härtung des Haupt-Stacks müsste an zwei Stellen nachgezogen werden (Divergenz-Risiko; der Zweck von FEAT-44-10 war "genau eine Kopie der Guards").

### Fix

Der duplizierte Stack (Empty-Guard, Frontmatter-Guard, getFileByPath/modify/refresh/atomicAdapterWrite) ist gelöscht; `applyReviewDecisions` ruft `safeNoteWrite` im Forward-Modus (Guards aktiv). Die Outcome-Klassifikation bleibt erhalten: `guard === 'empty-overwrite' | 'frontmatter-integrity'` wird zu `guarded`, alles andere zu `failed`.

## Akzeptanzkriterien

- [x] Revert einer Datei, die vor dem Task leer war, gelingt (Datei wird geleert).
- [x] Revert auf einen Vorher-Zustand mit kaputtem Frontmatter gelingt.
- [x] Traversal-Pfade werden im Revert-Modus weiterhin am Sink verweigert.
- [x] Forward-Writes verhalten sich unverändert (bestehende Tests grün).
- [x] applyReviewDecisions: indexierte Datei, die nur über `getAbstractFileByPath` auflösbar ist (getFileByPath null), geht über `vault.modify` statt roh über den Adapter.
- [x] applyReviewDecisions: guarded/failed-Klassifikation unverändert für die Bestands-Testfälle.

## Tests

- `src/core/utils/__tests__/safeNoteWrite.test.ts`: Revert-Modus-Suite (leerer Vorher-Zustand, kaputtes Frontmatter, Traversal bleibt zu, Forward-Guards unverändert).
- `src/ui/edit-review/__tests__/revertReviewed.test.ts`: Revert leerer Vorher-Zustand + kaputtes Vorher-Frontmatter end-to-end über revertReviewedFiles.
- `src/ui/edit-review/__tests__/postTaskReviewIO.test.ts`: FIX-44-19-Klasse (getFileByPath null, getAbstractFileByPath liefert TFile) schreibt über vault.modify.

## Key Files

- `src/core/utils/safeNoteWrite.ts`
- `src/ui/edit-review/postTaskReviewIO.ts`
