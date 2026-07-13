# FIX-55-01: Manuell eingetragene Modell-IDs sind im Chat-Model-Picker unsichtbar

> **Item**: FIX-55-01
> **Epic**: EPIC-26
> **Feature**: FEAT-26-05 (Chat-Header Model Picker)
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-13

## Symptom

Ein User traegt bei einem Provider ohne Model-Listing (ChatGPT OAuth / Codex, custom) ueber das Freitext-Feld im Tier-Slot eine Modell-ID ein (z.B. `gpt-5.6`), speichert, und findet das Modell danach nirgends: Der Chat-Model-Picker zeigt es nicht an, es laesst sich nicht pinnen. Auto-Tier-Routing nutzt es zwar stillschweigend, aber der User hat keinerlei Sichtbarkeit oder Kontrolle (GitHub Issue #55, Reporter fleps).

## Root Cause

Der manuelle Tier-Input schreibt `provider.tierOverrides[tier]` (ProviderDetailModal.renderManualTierControl, persistiert beim Save). Der Picker baut seine Zeilen aber ausschliesslich aus `provider.discoveredModels` (ChatModelPickerPopover.show, `const models = provider.discoveredModels ?? []`). Fuer Provider ohne Listing-Endpoint landet eine manuell getippte ID nie in discoveredModels, also nie im Picker. Zusaetzlich loest `resolveOverrideModel` (chatModelDropdown.ts) eine gepinnte ID nur gegen discoveredModels auf: selbst wenn die ID irgendwie gepinnt wuerde, bliebe der Pin beim Senden wirkungslos (modelOverrideActive bleibt false) und der Sticky-Restore (Issue #54.3) verwirft sie beim Reload.

Kette: Manual-Input schreibt tierOverrides → Picker liest nur discoveredModels → ID erscheint nie → kein Pin moeglich; und selbst mit Pin: resolveOverrideModel findet die ID nicht in discoveredModels → Override greift beim Senden nicht.

## Fix

1. Pure Helper `buildChatModelPickerRows(provider)` in `src/ui/sidebar/chatModelDropdown.ts`: merged discoveredModels mit allen tierOverrides-IDs, die nicht in discoveredModels vorkommen (dedupliziert, feste Tier-Reihenfolge flagship/mid/fast, manuelle Eintraege mit `manual: true` markiert).
2. `ChatModelPickerPopover` rendert die Zeilen aus dem Helper; manuelle Eintraege bekommen ein kleines i18n-Badge (`ui.sidebar.modelPickerManual`), sind selektierbar und pinnbar wie jedes discovered Modell.
3. `resolveOverrideModel` loest zusaetzlich IDs auf, die als tierOverride-Wert existieren (synthetisches `DiscoveredModel { id }`), damit Pin, Sticky-Restore und Effort-Aufloesung fuer manuelle IDs funktionieren.

## Regression test

`src/ui/sidebar/__tests__/chatModelPickerRows.test.ts`: tierOverride-ID ohne discovered-Eintrag erscheint genau einmal (auch wenn dieselbe ID in zwei Tiers steht); sobald Discovery dieselbe ID liefert, wird dedupliziert (kein manual-Duplikat); resolveOverrideModel loest die manuelle ID auf (Pin wirksam) und liefert weiterhin null fuer unbekannte IDs.

## Kontext

GitHub Issue #55 (https://github.com/pssah4/vault-operator/issues/55), verifiziert per adversarialer Code-Analyse am 2026-07-13.
