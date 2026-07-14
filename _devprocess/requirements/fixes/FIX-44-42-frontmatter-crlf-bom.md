# FIX-44-42: Frontmatter-Fence-Erkennung ist CRLF- und BOM-blind, update_frontmatter prependet zweiten Block

> **Item**: FIX-44-42
> **Epic**: EPIC-44
> **Feature**: FEAT-44-10 (resolveFrontmatterUpdate), FIX-44-09 (Frontmatter-Guard)
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-14

## Symptom

`update_frontmatter` auf eine Notiz mit Windows-Zeilenenden (CRLF) erkennt den vorhandenen Frontmatter-Block nicht und prependet einen ZWEITEN Block über den ersten. Der Frontmatter-Guard (FIX-44-09), der genau solche Strukturschäden abfangen soll, ist auf dieselbe Weise blind und lässt das Ergebnis durch. Dasselbe gilt für Notizen mit führendem UTF-8 BOM. Regression gegenüber dem früheren Schreibpfad über `fileManager.processFrontMatter`, der CRLF toleriert.

## Root Cause

`splitFrontmatter` (src/core/tools/vault/frontmatterEdit.ts:46) und `extractFrontmatter` (src/core/utils/frontmatterGuard.ts:41) splitten per `split('\n')` und vergleichen Zeilen exakt gegen `'---'`. Bei CRLF heißt die Zeile `'---\r'`, bei BOM heißt die erste Zeile `'﻿---'`; beide Vergleiche schlagen fehl, die Notiz gilt als frontmatter-frei.

Kette: CRLF-Notiz -> Fence-Vergleich `'---\r' !== '---'` -> fmText=null -> resolveFrontmatterUpdate baut neuen Block und stellt ihn VOR den kompletten Alt-Inhalt (inklusive des alten Blocks) -> checkFrontmatterIntegrity sieht `before.split('\n')[0] !== '---'` und returned null -> Doppel-Block landet auf der Platte.

## Fix

Ein gemeinsamer Splitter statt drei divergierender Fence-Regeln (deckt auch Review-Befund R4 ab):

1. Neues Modul `src/core/utils/frontmatterSplit.ts`: `splitNoteFrontmatter(content)` toleriert `\r\n` und führenden BOM, liefert BOM, dominanten Zeilenende-Stil, `opensWithFence`, LF-normalisierten YAML-Text und den Body mit UNVERÄNDERTEN Original-Zeilenenden. `renderFrontmatterBlock(yamlLf, lineEnding)` baut den Fence-Block im Stil der Datei wieder zusammen (CRLF-Dateien bleiben CRLF, kein stilles Konvertieren).
2. `frontmatterEdit.ts` nutzt den Splitter; `resolveFrontmatterUpdate` reassembliert mit BOM und Original-Zeilenende-Stil.
3. `frontmatterGuard.ts` nutzt den Splitter; damit profitieren auch edit_file, write_file, safeNoteWrite und das Post-Task-Review von der CRLF/BOM-Toleranz.
4. `OutputModeGenerator.splitFrontmatter` (src/core/ingest/OutputModeGenerator.ts:283) wird NICHT umgestellt: die dortige trim-basierte Fence-Regel ist bereits CRLF-tolerant, und der Rückgabe-Kontrakt ist ein anderer (roher Block INKLUSIVE Fences plus absorbierter Leerzeile, für die Ingest-Reassemblierung). Eine Umstellung würde die Blank-Line-Semantik ändern, ohne einen Fehler zu beheben. Im Code per Kommentar dokumentiert.

## Regression test

`src/core/utils/__tests__/frontmatterSplit.test.ts` (Splitter-Kontrakt: LF, CRLF, BOM, leerer Block, unterminierter Block, Zeilenende-Erhalt), CRLF/BOM-Fälle in `frontmatterPreviewGate.test.ts` (Doppel-Block-Reproduktion: update_frontmatter auf CRLF-Notiz erzeugt genau EINEN Block und behält CRLF) und `frontmatterGuard.test.ts` (Guard fängt zerstörte Fences auch in CRLF-Notizen).

## Kontext

Adversarialer Multi-Agent-Review 2026-07-14, Befund CONFIRMED (inklusive R4: drei divergierende Splitter-Implementierungen).
