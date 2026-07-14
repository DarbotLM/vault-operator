# FIX-44-50: User-editiertes Approval auf unmark überspringt store.remove, die Note bleibt Memory-Source

> **Item**: FIX-44-50
> **Epic**: EPIC-44
> **Feature**: FEAT-44-10 (Diff-Gate), FIX-44-13a (Memory-Source-Previews)
> **Status**: siehe BACKLOG.md
> **Prio**: P1 (high)
> **Created**: 2026-07-14

## Symptom

Editiert der Nutzer den Diff von `unmark_note_as_memory_source` im Approval-Gate und bestätigt, verschwindet der Frontmatter-Marker aus der Note, aber die Note bleibt in der MemorySourceStore-Registrierung. Sie wird weiter in Memory-v2-Facts extrahiert und erscheint weiter in `list_memory_source_notes`, obwohl der Nutzer die Extraktion gerade widerrufen hat. Privacy-relevant: das Unmark ist der Widerrufsweg.

## Root Cause

FIX-44-13a gab dem Memory-Source-Paar `previewEdit`. Damit wurde es vom finalContent-Zweig der Pipeline erreichbar (ToolExecutionPipeline, user-editierte Approvals): dort schreibt `safeNoteWrite` die editierte Version und `execute()` wird bewusst übersprungen, damit das Tool die User-Version nicht überschreibt. Für alle bisherigen previewEdit-Tools war die Datei der GESAMTE Effekt. Beim Memory-Source-Paar ist die Datei der sekundäre Effekt; der primäre (store.remove bzw. store.upsert plus sofortiger Indexer-Pass) lebte nur in `execute` und entfiel mit.

Kein Self-Heal: `FrontmatterIndexer.maybeRouteMemorySource` lässt registrierte Notes ohne Marker absichtlich weiter extrahieren.

Kette: previewEdit vorhanden -> User editiert Diff -> Approval mit finalContent -> safeNoteWrite schreibt, execute entfällt -> store.remove entfällt -> Registrierung persistiert -> Extraktion läuft weiter.

## Fix

Reviewer-Option (a): optionaler Hook `applyNonFileEffects(input, finalContent)` auf `EditPreviewProvider` (src/core/tools/editPreview.ts), von der Pipeline NACH erfolgreichem `safeNoteWrite` im finalContent-Zweig aufgerufen (Guard `hasNonFileEffects`).

- `UnmarkNoteAsMemorySourceTool.applyNonFileEffects`: validiert den Pfad und ruft `store.remove(safe)`. Fehlender Store wirft (Pipeline meldet den Fehler im Tool-Result statt Erfolg vorzutäuschen).
- `MarkNoteAsMemorySourceTool.applyNonFileEffects`: registriert NUR wenn die editierte User-Version noch einen truthy Marker trägt (`contentCarriesMemorySourceMarker`, neues Shared-Modul src/core/tools/vault/memorySourceMarker.ts). Ein Edit, der `memory-source: true` entfernt, ist ein Veto gegen die Registrierung selbst. Bei Registrierung läuft wie im execute-Pfad sofort `frontmatterIndexer.indexNote`.
- Hook-Fehler werden nicht verschluckt: die Pipeline hängt eine WARNING an das Tool-Result an.

## Regression test

`src/core/tool-execution/__tests__/notePathGovernanceAndEffects.test.ts` (echte Tools in der Pipeline, kein Stub): editiertes Approval auf unmark endet mit `store.remove` bei übersprungenem `execute`; editiertes Approval auf mark mit erhaltenem Marker registriert und triggert den Indexer; entfernt der User den Marker im Edit, wird NICHT registriert.

## Kontext

Adversarialer Review 2026-07-14 auf Branch fix/e44-vault-tools, Befund high/CONFIRMED. Erste previewEdit-Tools, deren Effekt nicht rein die Datei ist; exakt die "Gate lügt"-Klasse, die EPIC-44 schließt.
