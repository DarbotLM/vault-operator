# FIX-42-06-01: main.js strikt unter die Obsidian-Sync-5-MB-Schwelle

> Status/Phase im BACKLOG. Epic: EPIC-42. Priorität P2 (Candidates).

## Problem

main.js liegt nach EPIC-42 bei 5.14 MB. Obsidian Sync nutzt 5 MB als
Schwelle für die Sync-Entscheidung. Das Ziel ist strikt unter 5.0 MB.

Wichtig zur Abgrenzung: Die Lokalisierung ist NICHT die Ursache. Schon vor
EPIC-42 lag main.js bei 5.04 MB (Merge-Base b87cbb02). Die on-demand
Language Packs (FEAT-42-05) haben den durch das Bündeln entstandenen
Zuwachs (bis 7.83 MB) wieder entfernt; die Lokalisierung trägt im Bundle
faktisch nichts mehr bei. Der verbleibende Überhang ist Bestand.

## Kandidaten (nach Aufwand/Risiko sortiert)

1. **bundled-skills.ts extern laden (~265 KB, empfohlen).** Nach demselben
   Muster wie die Language Packs (generateLocaleHashes / buildLocaleSpec /
   OptionalAssetManager). Self-Authored Skills sind nicht Boot-kritisch,
   werden erst bei Skill-Nutzung gebraucht. Ergäbe ca. 4.87 MB. Niedriges
   Risiko.
2. **sql.js-WASM extern (~989 KB, hohes Risiko).** `bundled-wasm.ts` ist
   der KnowledgeDB-Kern und wird beim Boot gebraucht. Externalisierung
   hieße: Frischinstallation offline ohne DB bis das WASM geladen ist.
   Eigener größerer Umbau am Boot-Pfad, nicht in dieser Welle.

## Empfehlung

Kandidat 1 (bundled-skills extern). Eigene Entscheidung des Users, bewusst
NICHT Teil der i18n-Welle, weil es Nicht-i18n-Code degradiert (Skills bei
Frischinstallation erst nach Download da).

## Akzeptanzkriterien

- main.js < 5.0 MB gemessen.
- Skills bei Bedarf on-demand geladen, Hash-verifiziert, Fallback sauber.
- Suite grün, kein Boot-Regress.
