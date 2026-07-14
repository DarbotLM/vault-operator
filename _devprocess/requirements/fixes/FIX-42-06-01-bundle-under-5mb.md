# FIX-42-06-01: main.js strikt unter die Obsidian-Sync-5-MB-Schwelle

## Reasoned exception

87 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> Status/Phase im BACKLOG. Epic: EPIC-42. Priorität P2. **Done 2026-07-04.**

## Problem

main.js lag nach EPIC-42 bei 5.14 MB. Obsidian Sync nutzt 5 MB als
Schwelle für die Sync-Entscheidung. Das Ziel war strikt unter 5.0 MB.

Wichtig zur Abgrenzung: Die Lokalisierung ist NICHT die Ursache. Schon vor
EPIC-42 lag main.js bei 5.04 MB (Merge-Base b87cbb02). Die on-demand
Language Packs (FEAT-42-05) haben den durch das Bündeln entstandenen
Zuwachs (bis 7.83 MB) wieder entfernt; die Lokalisierung trägt im Bundle
faktisch nichts mehr bei. Der verbleibende Überhang war Bestand.

## Gewählte Lösung (Kurswechsel gegenüber dem Spec-Entwurf)

Statt des ursprünglich empfohlenen Kandidaten 1 (bundled-skills extern,
~265 KB) wurden die Reranker-Bibliotheken externalisiert:
`@huggingface/transformers` + `onnxruntime-web` raus aus main.js in ein
neues Optional Asset **reranker-bundle.js** (616 KB minifiziert, ~500 KB
Ersparnis in main.js). Begründung: größerer Hebel, und die Libs waren
ohnehin nur für den optionalen Reranker da, der bereits ein Optional
Asset (WASM) voraussetzte. Skills bleiben gebündelt und damit bei
Frischinstallation sofort verfügbar.

Ergebnis: **main.js 4644 KB** (Budget neu gepinnt auf 5000 KB in
perf-budget.yml), **reranker-bundle.js 616 KB** (neues Budget 800 KB).

## How It Works

1. **Build**: `esbuild.config.mjs` `generateOfficeBundles()` hat ein
   drittes Target: Entry `src/core/assets/bundle-entries/reranker-entry.ts`
   nach `reranker-bundle.js` (browser, cjs, minified). In den
   main.js-Externals stehen `@huggingface/transformers`,
   `onnxruntime-web`, `onnxruntime-web/wasm`. Der Build pinnt die SHA256
   nach `src/_generated/asset-bundle-hashes.ts`
   (`RERANKER_JS_BUNDLE_SHA256`, re-exportiert via
   `src/core/assets/assetHashes.ts`).
2. **ORT-Ordering-Fallstrick (load-bearing)**:
   `@huggingface/transformers` wählt sein ONNX-Backend zur
   Modul-Init-Zeit. Electron-Renderer melden `process.versions.node`,
   also fiele transformers auf `onnxruntime-node` zurück (kein `.wasm`,
   Reranker still tot). `bundle-entries/ort-register.ts` setzt als
   Modul-Seiteneffekt `globalThis[Symbol.for('onnxruntime')]` auf den
   `onnxruntime-web/wasm`-Build; `reranker-entry.ts` importiert
   ort-register VOR transformers (ESM source-order, Import-Reihenfolge
   ist tragend).
3. **Runtime-Load**: `BundleLoader.loadRerankerBundle()` lädt via
   `OptionalAssetManager.load()` (Doppel-Hash-Check), evaluiert per
   indirektem Function-Konstruktor (Pattern G) und cached
   `{ transformers, ort }` pro Session. `RerankerService.initBackend()`
   bezieht beide Hälften: JS-Bundle über `plugin.bundleLoader`, WASM
   weiter über `buildRerankerSpec`. Fehlt eines, fail-open (Rerank wird
   übersprungen, Notice/Warn, kein Boot-Regress).
4. **Install-UX (No-Silent-Install)**: drei explizite Wege --
   FirstRunWizard-Eintrag "Reranker (library)" (recommended), Settings >
   Optional assets (`renderRerankerLib`, install-from-file möglich),
   In-Chat-Install-Karte über `ctx.onOptionalAssetRequired`
   (`AgentSidebarView.showInstallPromptCard`, durchgereicht via
   AgentTask-Callbacks -> ToolExecutionPipeline -> ToolExecutionContext;
   genutzt von den `*WithPrompt`-Loadern der Office/PDF-Tools).
5. **Release**: release.yml lädt reranker-bundle.js zusätzlich ins
   `${version}-assets`-Release (copy-Step, Attestation subject-path,
   files-Liste). Download-URL im Spec-Builder zeigt auf das public Repo
   `pssah4/vault-operator` (Assets erst nach sync-public auflösbar,
   by design). `.gitignore` führt reranker-bundle.js als Build-Artefakt.

## Key Files

- `src/core/assets/bundle-entries/ort-register.ts` (NEU, ORT-Symbol-Hook)
- `src/core/assets/bundle-entries/reranker-entry.ts` (NEU, Bundle-Entry)
- `src/core/assets/BundleLoader.ts` (loadRerankerBundle + *WithPrompt + requestOptionalAsset)
- `src/core/assets/OptionalAssetManager.ts` (`buildRerankerJsBundleSpec`, id `reranker-bundle`)
- `src/core/assets/assetHashes.ts` (Re-Export RERANKER_JS_BUNDLE_SHA256)
- `src/core/knowledge/RerankerService.ts` (initBackend über BundleLoader)
- `src/ui/AgentSidebarView.ts` (showInstallPromptCard), `src/ui/modals/FirstRunWizardModal.ts`, `src/ui/settings/OptionalAssetsTab.ts`
- `.github/workflows/release.yml`, `.github/workflows/perf-budget.yml`, `.gitignore`
- Tests: `src/core/assets/__tests__/BundleLoader.test.ts` (14 Tests)

## Akzeptanzkriterien (verifiziert 2026-07-04)

- main.js < 5.0 MB gemessen: 4644 KB. Erfüllt.
- On-demand geladen, Hash-verifiziert, Fallback sauber (fail-open ohne
  Boot-Regress). Erfüllt.
- Suite grün: 4012 passed + 14 neue BundleLoader-Tests, tsc clean,
  Inventory-Gate 0, Lint auf Delta-Dateien 0 Errors. Erfüllt.
