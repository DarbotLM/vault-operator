# FIX-55-02: Freitext-Input fuer manuelle Modell-IDs rendert kaputt (Select-Styling auf Text-Input)

> **Item**: FIX-55-02
> **Epic**: EPIC-26
> **Feature**: FEAT-26-03 (Provider-Detail-Modal)
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-13

## Symptom

Waehlt der User im Tier-Slot "Enter model ID manually...", erscheint statt eines normalen Text-Eingabefelds ein visuell kaputtes Control: Chevron-Hintergrundbild eines Dropdowns, falsches Padding, kein Text-Cursor-Feedback. Zusaetzlich schlaegt der Placeholder die laengst vom Backend zurueckgezogene ID `gpt-5.3-codex` vor (GitHub Issue #55).

## Root Cause

`renderManualTierControl` (ProviderDetailModal.ts) erzeugt das `<input type="text">` mit `cls: 'dropdown mcm-tier-dropdown mcm-tier-manual-input'`. Obsidian-Core stylt `.dropdown` fuer `<select>`-Elemente (appearance:none, Chevron als background-image, Select-Padding); auf einem Text-Input zerlegt das die Optik. styles.css hat keine eigene Regel fuer `.mcm-tier-manual-input`, das Feld erbt also nur das Select-Styling. Der Placeholder-Key `settings.providers.tier.manualPlaceholder` traegt in en + allen 8 Packs das Beispiel `gpt-5.3-codex`, eine ID, die der Codex-Backend inzwischen mit 400 ablehnt.

Kette: cls 'dropdown' auf Text-Input → Obsidian-Select-Styles greifen → kaputtes Rendering; kein eigener CSS-Hook → nichts korrigiert es; veralteter Placeholder → User tippt eine tote ID ab.

## Fix

1. `dropdown` und `mcm-tier-dropdown` Klassen vom Text-Input entfernen; nur noch `mcm-tier-manual-input` (Konstante `MANUAL_TIER_INPUT_CLS` in manualModelEntry.ts, damit testbar).
2. Neue Regel `.provider-detail-modal .mcm-tier-manual-input` in styles.css: Text-Input-Look, gleiche Breite wie die Tier-Dropdowns (width 100%, max-width 320px), kein `!important`, kein Duplikat-Selektor (Review-Bot CSS-Lint).
3. Placeholder auf aktuelles Beispiel `gpt-5.6` in en.ts und allen 8 Packs.

## Regression test

`src/ui/settings/__tests__/manualModelEntry.test.ts`: MANUAL_TIER_INPUT_CLS enthaelt keine 'dropdown'-Klasse; styles.css enthaelt eine `.mcm-tier-manual-input`-Regel; en-Placeholder nennt keine zurueckgezogene ID mehr (kein `gpt-5.3-codex`), sondern `gpt-5.6`.

## Kontext

GitHub Issue #55 (https://github.com/pssah4/vault-operator/issues/55), verifiziert per adversarialer Code-Analyse am 2026-07-13.
