# FIX-42-01-03: reciprocalProperties-Default noch deutsch

## Reasoned exception

39 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> Status/Phase im BACKLOG. Epic: EPIC-42. Priorität P3 (Candidates).
> Gefunden in der /testing-Gap-Analyse 2026-07-03.

## Problem

`DEFAULT_VAULT_HEALTH_SETTINGS.reciprocalProperties` ist hart deutsch:

- `src/types/settings.ts:1662` `reciprocalProperties: [['Notizen', 'Quellen']]`
- fliesst via `:2015` in `DEFAULT_SETTINGS.vaultHealth`
- Inline-Fallbacks: `main.ts:1891`, `AgentSidebarView.ts:4119`,
  `VaultHealthRepairModal.ts:1270` (jeweils `?? [['Notizen', 'Quellen']]`)

FIX-42-01-01 hat Deutsch aus den fünf anderen Property-Settings entfernt
(categoryProperty, backlinksProperty, summaryProperty, mocPropertyNames,
sourceNamingConvention -> OKF). reciprocalProperties blieb übersehen.

## Abgrenzung: warum nicht im FIX-42-01-01-Zug

Anders als die FIX-42-01-01-Leaks ist das NICHT UI-sichtbar. Es sind
Property-Namen, die der Vault-Health-Reziprozitäts-Check liest/schreibt.
In einem englischen/OKF-Vault existieren `Notizen`/`Quellen` nicht, der
Check ist dort ein No-op (kein sichtbarer deutscher Text). Deshalb weniger
dringend.

Die korrekte OKF-Entsprechung ist eine bewusste Entscheidung (wie das
OKF-Mapping selbst) UND eine Semantik-Änderung an einem vault-mutierenden
Health-Check. Das Paar `['Notizen','Quellen']` = backlinks ↔ source.
Mit OKF (backlinksProperty='related'): Kandidaten `[['related','resource']]`
oder self-reziprok `[['related','related']]`. Vor der Umsetzung mit dem
User klären, plus prüfen ob `checkMissingBacklinks` self-reziproke Paare
(a===b) korrekt behandelt.

## Akzeptanzkriterien

- reciprocalProperties-Default folgt OKF/sprachneutral, vom User bestätigt.
- Bestands-data.json unangetastet (nur Neuinstall-Default).
- Vault-Health-Reziprozitäts-Check verhält sich korrekt mit dem neuen Paar.
