# FIX-44-53: Verschluckter Frontmatter-Fehler meldet Erfolg, Indexer re-registriert die unmarkte Note

> **Item**: FIX-44-53
> **Epic**: EPIC-44
> **Feature**: FIX-44-13a, FIX-44-09 (Frontmatter-Guard)
> **Status**: siehe BACKLOG.md
> **Prio**: P2 (low)
> **Created**: 2026-07-14

## Symptom

Schlägt in `unmark_note_as_memory_source` das Frontmatter-Clear fehl (FIX-44-09-Guard-Ablehnung oder vault.modify-Fehler), meldet das Tool trotzdem "no longer marked as memory-source". Der Marker bleibt in der Note; beim nächsten FrontmatterIndexer-Pass sieht `maybeRouteMemorySource` fromFrontmatter=true und nicht-registriert und re-upsertet die Note. Das gerade approvte Unmark wird still rückgängig gemacht. Spiegelbildlich meldet mark Erfolg, obwohl der previewte-und-approvte Diff nie gelandet ist.

## Root Cause

Vom alten processFrontMatter-Pfad geerbtes Swallow-Pattern (catch mit console.warn, danach unbedingte Erfolgszeile). Die Einsätze haben sich mit FIX-44-13a geändert: das Gate zeigt jetzt einen Diff, der behauptet, dass genau dieser Write passiert.

## Fix

Beide Tools erfassen den Frontmatter-Fehler (`fmFailure`) und degradieren ehrlich:

- unmark: Error-Result "DB registration removed, but clearing the 'memory-source' frontmatter property FAILED: <reason>" inklusive Re-Registrierungs-Warnung und Retry-Hinweis.
- mark: Error-Result "registered in the DB (extraction will run), but writing 'memory-source: true' to the frontmatter FAILED: <reason>".

Der console.warn-Log bleibt. Reviewer-Nebenidee (Tombstone gegen die Re-Registrierungs-Schleife) bewusst NICHT umgesetzt: das ehrliche Error-Result gibt Agent und Nutzer den Retry-Pfad, ein Tombstone-Zustand im Store wäre ein neues Konsistenz-Regime für einen seltenen Fehlerfall.

## Regression test

`src/core/tools/vault/__tests__/memorySourceMarkerFailureHonesty.test.ts`: unmark mit fehlschlagendem vault.modify liefert Error-Result mit Grund, "removed" und Re-Register-Warnung statt der Erfolgszeile; mark analog; Erfolgsfall unverändert.

## Kontext

Adversarialer Review 2026-07-14, Befund low/CONFIRMED, billig geschlossen.
