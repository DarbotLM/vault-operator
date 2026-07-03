# FEAT-42-05: Übersetzungen für 8 Zielsprachen + Tooling

> Status/Phase im BACKLOG. Epic: EPIC-42. Depends-on: FEAT-42-01, FEAT-42-04.

## Anforderung

Vollständige Locale-Dateien de, zh, zh-TW, ja, ko, es, fr, ru als flache
.ts-Maps (Format wie en.ts), typisiert als `Record<TranslationKey, string>`
(Compile-Time-Key-Parität). Registry in src/i18n/index.ts auf 9 Locales.

## Tooling

- scripts/i18n/export-chunks.mjs: parst en.ts, Namespace-Chunks à 100-150 Keys
  als JSON, Diff-Modus für Delta-Keys gegen Ziel-Locale.
- scripts/i18n/fill-missing.mjs: fehlende Keys mit englischem Wert +
  TODO(i18n)-Marker (Build bleibt grün, offene Übersetzungen greppbar).
- Übersetzung LLM-gestützt, Chunk-weise, mit festem Prompt: Glossar pro
  Sprache (unübersetzt: Vault, Embedding, MCP, Provider, Token, Checkpoint,
  Prompt, Produktnamen), Obsidian-eigene UI-Begriffe der Zielsprache als
  Referenz, Stilregeln (kein Em-Dash, keine Emojis, {{var}} byte-identisch,
  ähnliche Länge, de per Du analog Obsidian).
- Reihenfolge: de als Pilot (Maintainer-Review), dann es/fr/ru, dann
  zh/zh-TW/ja/ko.

## Pflegeprozess (Referenz nach Implementierung)

Neuer en-Key -> TS-Fehler in 8 Locale-Dateien -> fill-missing.mjs ->
Übersetzungs-Sammel-Pass vor Release.

## Akzeptanzkriterien

- Paritätstests grün für alle 9 Locales (Key-Sets, {{var}}, Stilregeln).
- Obsidian-de zeigt deutsche UI; unbekannte Locale (pt) fällt auf en zurück.
- Bundle-Size gemessen, Zuwachs < 1.2 MB, dokumentiert.
