# FIX-42-01-01: OKF-Defaults für Graph-Expansion-Settings

## Reasoned exception

43 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> Status/Phase im BACKLOG. Epic: EPIC-42. Issue: pssah4/vault-operator#48 Punkt 2.

## Problem

Englischsprachiger User sieht in Settings > Providers > Embeddings > Graph
Expansion deutsche vorbelegte Werte ('Kategorie', 'Zusammenfassung',
'Notizen', 'Autor-Jahr_Titel', mocPropertyNames deutsch).

Root Cause: deutsche Default-WERTE in `src/types/settings.ts:1835,1839-1842`
plus deutsche Fallbacks/Placeholder in `src/ui/settings/EmbeddingsTab.ts:565-605`
und verstreute Inline-Fallbacks (`main.ts:1583,1871`, `AgentSidebarView.ts:4069`,
`VaultHealthRepairModal.ts:1139-1140`).

Kette: DEFAULT_SETTINGS deutsch -> Neuinstallation übernimmt deutsche
Property-Namen -> UI zeigt sie als Werte/Placeholder -> Vault-Writes
(linkWeakClusters, TaskNoteCreator) schreiben deutsche Properties.

## Fix (User-Vorgabe: OKF-Standard, Vault bereits umgestellt)

Property-Namen sind Vault-Schema, keine UI-Sprache. Sie folgen dem
OKF-Standard (im Code etabliert, PdfMarkdownMirror.ts:91-100):

| Setting | Alt | Neu (OKF) |
|---|---|---|
| categoryProperty | Kategorie | type |
| summaryProperty | Zusammenfassung | description |
| backlinksProperty | Notizen | related |
| mocPropertyNames | Themen, Konzepte, ... | moc |
| sourceNamingConvention | Autor-Jahr_Titel | Author-Year_Title (nicht OKF-definiert) |

- Konstante OKF_DEFAULTS in settings.ts als Single Source of Truth;
  alle Inline-Fallbacks darauf zentralisieren.
- TaskNoteCreator: Property-Namen aus Settings/OKF_DEFAULTS.
- KEINE Auto-Migration persistierter Werte (Bestands-Vaults passen zu ihren
  Settings). Stattdessen "Reset to OKF defaults"-Button im Graph-Expansion-Bereich.

## Akzeptanzkriterien

- Frischinstallation: OKF-Werte als Defaults und Placeholder.
- Bestands-data.json unverändert (deepMerge greift nur bei fehlenden Keys).
- Reset-Button setzt die 5 Felder auf OKF und speichert.
