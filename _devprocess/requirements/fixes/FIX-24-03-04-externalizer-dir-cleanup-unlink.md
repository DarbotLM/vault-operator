# FIX-24-03-04: Externalizer-Cleanup versuchte unlink auf Verzeichnissen

> **Item**: FIX-24-03-04
> **Feature**: FEAT-24-03 (Externalizer, ADR-063)
> **Epic**: EPIC-24
> **Priorität**: P2 (tmp-Verzeichnisse leaken bis zum nächsten Plugin-Start; Sweeper scheitert am selben Fehler)
> **Status**: siehe BACKLOG.md
> **Entdeckt**: 2026-07-03 (User-Live-Log: `EPERM ... unlink '.../cache/tmp/task-...'` nach jedem Task)

## Root Cause

`removeWithRetry` nutzte für ALLE Pfade `fs.remove()`, das auf Obsidians `DataAdapter.remove()` und damit node `unlink` mappt. `unlink` auf ein VERZEICHNIS liefert auf macOS EPERM — derselbe Code, den der iCloud-Transient-Retry (FIX-24-03-02/03) als "vorübergehend" einstuft. Der Retry-Loop verbrannte also alle vier Versuche an einem Fehler, der nie erfolgreich werden konnte, und der Orphan-Sweeper beim nächsten Start scheiterte identisch: Task-tmp-Verzeichnisse leakten dauerhaft.

## Fix

- `FileAdapter.rmdir?(path, recursive)` als optionales Interface-Member; `VaultDataFileAdapter` delegiert an `DataAdapter.rmdir`.
- `removeWithRetry(fs, path, isDirectory)` nutzt für Verzeichnisse `rmdir(recursive)`; beide Verzeichnis-Call-Sites (Task-Cleanup, Orphan-Sweeper) markiert. Dateien unverändert.

## Verifikation

24 bestehende Externalizer-Tests grün, tsc clean. Live-Erwartung: `[Externalize] Cleaned up .vault-operator/cache/tmp/task-...` statt der EPERM-Warnung; keine wachsende tmp-Verzeichnisliste mehr.
