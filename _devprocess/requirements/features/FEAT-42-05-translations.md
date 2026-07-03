# FEAT-42-05: Übersetzungen für 8 Zielsprachen (on-demand Language Packs)

> Status/Phase im BACKLOG. Epic: EPIC-42. Depends-on: FEAT-42-01, FEAT-42-04.
> Referenzdoku nach Implementierung (2026-07-03).

## Kontext und Architektur-Entscheidung

Ursprünglich als gebündelte `.ts`-Locale-Dateien geplant. Messung zeigte:
alle 9 Sprachen gebündelt ergaben main.js **7.83 MB** (CJK/kyrillisch =
3 Byte/Zeichen, 8 zusätzliche Tabellen à ~2477 Keys). Das riss Obsidian
Syncs 5-MB-Schwelle. Umgestellt auf **on-demand Language Packs**: Englisch
bleibt gebündelt, die 8 anderen Sprachen werden als JSON-Assets on-demand
geladen. Ergebnis: main.js **5.14 MB** (die Lokalisierung wiegt im Bundle
faktisch nichts mehr).

## How It Works

- **Quelle:** `src/i18n/locales/packs/<code>.json` (eingecheckt, paritäts-
  getestet, 2477 Keys je Pack). Englisch bleibt `src/i18n/locales/en.ts`
  gebündelt und ist die Fallback-Ebene.
- **Build:** `generateLocaleHashes()` in esbuild.config.mjs kopiert jeden
  Pack als `locale-<code>.json` ins Repo-Root (Release-Asset-Name), hasht
  ihn (SHA256) und schreibt `src/_generated/locale-hashes.ts`
  (`LOCALE_PACK_SHA256`). Läuft vor dem Haupt-Build, damit main.js die
  Hashes einkompiliert.
- **Verteilung:** Die Packs hängen am `${version}-assets`-GitHub-Release
  (release.yml), nicht am Plugin-Tag. Deploy kopiert sie in den Vault
  (`assets/` und `cache/assets/`).
- **Runtime:** `getLanguage()` bestimmt das Locale. Bei en passiert nichts
  (gebündelt). Bei != en lädt `applyLocalePackAtBoot()` (main.ts, vor
  `markShellReady()`) das installierte Pack via `OptionalAssetManager.loadJson`
  (doppelte Hash-Prüfung: Sidecar + Content) und wendet es mit
  `applyLocalePack()` an (gemerged auf en). Fehlt das Pack, bleibt die UI
  englisch und eine einmalige klickbare Notice bietet den Download an
  (nie automatisch, Obsidian-Policy). `localePackPromptedFor` verhindert
  wiederholtes Nachfragen.
- **Settings:** OptionalAssetsTab zeigt einen "Language pack"-Block nur bei
  Nicht-en-Locale (`renderOptionalAssetBlock` wiederverwendet).

## Key Files

- src/i18n/index.ts (resolveLocale, applyLocalePack, needsLocalePack, localePackFilename)
- src/i18n/localePacks.ts (activeLocaleSpec, loadInstalledLocalePack, LOCALE_LABELS)
- src/i18n/locales/packs/*.json (die 8 Übersetzungen)
- src/core/assets/OptionalAssetManager.ts (buildLocaleSpec, loadJson, sha256Hex)
- esbuild.config.mjs (generateLocaleHashes, Deploy-Copy)
- src/main.ts (applyLocalePackAtBoot)
- .github/workflows/release.yml (Locale-Assets am -assets-Tag)

## Tooling

- scripts/i18n/export-chunks.mjs: en.ts -> Namespace-Chunks (Diff-Modus für Delta).
- scripts/i18n/assemble-locale.mjs: Chunks -> Pack, erzwingt Key-Parität gegen en.
- scripts/i18n/fill-missing.mjs: fehlende Keys mit en-Fallback + TODO(i18n).
- scripts/i18n/merge-keys.mjs: kollisionssicheres Mergen neuer Keys in en.ts.

## Pflegeprozess

Neuer en-Key -> Paritätstest wird rot (localeParity.test.ts prüft die
JSON-Packs) -> `export-chunks.mjs --diff <locale>` liefert die Delta-Keys
-> übersetzen und in packs/<code>.json einfügen (en-Key-Reihenfolge) ->
Build erzeugt neue Hashes -> nächstes Release liefert die aktualisierten
Packs aus.

## Akzeptanzkriterien (erfüllt)

- Paritätstests grün für alle 8 Packs (Key-Sets, {{var}}, kein Em-Dash/Emoji).
- Obsidian-de zeigt deutsche UI (End-to-End verifiziert: disk == sidecar ==
  pinned Hash); unbekannte Locale (pt) fällt auf en zurück.
- main.js 5.14 MB (unter der 5-MB-Sync-Schwelle bleibt ein Folge-Item, siehe
  FIX-42-06-01 im Backlog; die Lokalisierung selbst trägt nichts mehr bei).
