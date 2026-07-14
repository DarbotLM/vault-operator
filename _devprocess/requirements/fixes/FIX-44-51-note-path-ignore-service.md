# FIX-44-51: note_path-Tools umgehen IgnoreService (ignored/protected)

> **Item**: FIX-44-51
> **Epic**: EPIC-44
> **Feature**: AUDIT-034 M-10 (PATH_INPUT_KEYS), FIX-44-13a
> **Status**: siehe BACKLOG.md
> **Prio**: P1 (medium)
> **Created**: 2026-07-14

## Symptom

`mark_note_as_memory_source` auf eine Note unter einem ignored oder protected Ordner schreibt Frontmatter in die Note UND registriert sie für Memory-Extraktion, komplett an der Governance-Schicht vorbei, die jeder pfad-adressierte Write beachtet.

## Root Cause

`validatePaths` in der Pipeline prüft nur `input.path` plus die PATH_INPUT_KEYS-Map (AUDIT-034 M-10). Das Memory-Source-Paar adressiert seine Note über `note_path` und stand in keiner von beiden, also liefen isIgnored/isProtected nie. `validateVaultRelativePath` deklariert die IgnoreService-Prüfung explizit als Caller-Aufgabe, und kein Caller tat es. Vorbestehende Lücke (auch der alte processFrontMatter-Pfad schrieb dorthin), aber der Branch führte `writeTargetPath` genau deshalb ein, weil note_path-Tools vom pfad-basierten Plumbing übersehen wurden, und ließ die Governance-Prüfung auf derselben Naht blind.

## Fix

Beide Tools in `PATH_INPUT_KEYS` gelistet mit `{ key: 'note_path', write: true }` (beide modifizieren die Note). Damit laufen isIgnored und (write-seitig) isProtected wie bei move_file/extract_zip/generate_canvas.

## Regression test

`src/core/tool-execution/__tests__/notePathGovernanceAndEffects.test.ts`: mark auf ignored Pfad wird VOR Approval und vor jedem Effekt verweigert (kein Approval-Callback, kein upsert, kein Write); unmark auf protected Pfad wird verweigert.

## Kontext

Adversarialer Review 2026-07-14, Befund medium/CONFIRMED. Gleiche Klasse wie AUDIT-034 M-10.
