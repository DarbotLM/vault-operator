# FIX-44-52: writeTargetPath nutzt den rohen Input-String, Checkpoint/Cache können den falschen Pfad keyen

> **Item**: FIX-44-52
> **Epic**: EPIC-44
> **Feature**: FIX-44-13a (writeTargetPath)
> **Status**: siehe BACKLOG.md
> **Prio**: P2 (low)
> **Created**: 2026-07-14

## Symptom

Bei Inputs wie `Notes\N.md` oder `/Notes/N.md` snapshottet der Pre-Write-Checkpoint einen Pfad-String, der keine Datei benennt, und die Read-Cache-Invalidierung läuft gegen denselben toten Key. Der eigentliche Write landet auf dem normalisierten Pfad: kein Undo-Snapshot der echten Datei, stale Cached-Reads überleben den Write.

## Root Cause

`writeTargetPath` gab `input.path`/`input.note_path` wörtlich zurück, während die Tools und `safeNoteWrite` über `validateVaultRelativePath` normalisieren (Backslashes zu `/`, führendes `/` gestrippt). Geringe Eintrittswahrscheinlichkeit (Modelle emittieren selten solche Pfade), aber es hebelt genau das Sicherheitsnetz aus, das der Branch auf note_path-Tools ausgedehnt hat.

## Fix

`writeTargetPath` normalisiert über `validateVaultRelativePath` und fällt bei Ablehnung auf den rohen String zurück (so ein Call wird downstream ohnehin verweigert; das Invalidieren des rohen Cache-Keys bleibt harmlos).

## Regression test

`src/core/tool-execution/__tests__/notePathGovernanceAndEffects.test.ts`: mark mit `Notes\N.md` snapshottet `Notes/N.md`.

## Kontext

Adversarialer Review 2026-07-14, Befund low/CONFIRMED, billig geschlossen.
