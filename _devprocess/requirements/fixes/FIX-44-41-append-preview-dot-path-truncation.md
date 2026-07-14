# FIX-44-41: AppendToFileTool previewt existierende Dot-Pfad-Dateien als "neu", Approve mit User-Edit trunkiert die Datei

> **Item**: FIX-44-41
> **Epic**: EPIC-44
> **Feature**: FEAT-44-10 (Diff-Gate), FIX-01-07-04 (Dot-Pfad-Klasse)
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-14

## Symptom

`append_to_file` auf eine EXISTIERENDE Datei unter einem Dot-Pfad (z.B. `.vault-operator/skill-data/log.md`) zeigt im Approval-Gate einen "neue Datei"-Diff, dessen after-Inhalt nur aus dem angehängten Chunk besteht. Editiert der Nutzer diesen Vorschlag im Diff und bestätigt, schreibt die Pipeline über den finalContent-Pfad den Chunk als VOLLSTÄNDIGEN Dateiinhalt. Der bisherige Inhalt der Datei ist weg.

## Root Cause

`AppendToFileTool.previewEdit` (src/core/tools/vault/AppendToFileTool.ts:76) löst das Ziel ausschließlich über `vault.getAbstractFileByPath` auf. Dot-Pfade liegen außerhalb des Obsidian-Datei-Index, der Lookup liefert null, und der Preview behandelt die Datei als neu (`before: ''`, `after: content`, `isNew: true`). WriteFileTool und EditFileTool haben für genau diese Klasse seit FIX-01-07-04 / FEAT-29-05 einen `adapter.exists` + `adapter.read` Fallback, AppendToFileTool nicht.

Kette: Dot-Pfad -> getAbstractFileByPath=null -> Preview "neu" mit after=Chunk -> User editiert und bestätigt -> Pipeline schreibt finalContent via safeNoteWrite als Gesamtinhalt -> Datei trunkiert.

Zweite Instanz derselben Blindheit: `execute` selbst. Für eine existierende, aber nicht indizierte Datei läuft execute in den Create-Zweig (`vault.create`) statt anzuhängen. Damit würde selbst ein Approve OHNE User-Edit gegen den Preview-Kontrakt verstoßen (previewEdit MUSS liefern, was execute schreiben würde).

## Fix

1. `previewEdit`: nach dem TFile-Lookup Fallback auf `adapter.exists`/`adapter.read` (Pattern aus WriteFileTool.previewEdit). Der echte before-Inhalt geht in den Diff und in `resolveAppend`, damit finalContent-Edits auf dem vollständigen after-Stand basieren.
2. `execute`: gleicher Fallback. Existiert die Datei laut Adapter, wird gelesen, angehängt und über `atomicAdapterWrite` geschrieben (temp+rename, FIX-01-07-04-Parität). Der Create-Zweig bleibt für tatsächlich neue Dateien unverändert.

## Regression test

`src/core/tools/vault/__tests__/AppendToFileTool.hiddenPaths.test.ts`: existierende Dot-Pfad-Datei (getAbstractFileByPath=null, adapter.exists=true) previewt mit echtem before-Inhalt, after enthält den bisherigen Inhalt plus Chunk, `isNew` bleibt unset; execute schreibt denselben after-Inhalt über den Adapter (Preview===Execute-Invariante); previewEdit schreibt nie.

## Kontext

Adversarialer Multi-Agent-Review 2026-07-14, Befund CONFIRMED. Gleiche Dot-Pfad-Klasse wie FIX-01-07-04 (Post-Task-Review nullte Dot-Pfad-Dateien).
