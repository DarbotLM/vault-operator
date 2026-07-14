# FIX-28-04: Release-Jobs fuehren veraenderlichen Fremdcode aus

> **Item**: FIX-28-04
> **Epic**: EPIC-28
> **Refs**: AUDIT-034, Codex-Audit 2026-07-14 H-3
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Schwere**: Medium (Codex sagte High; adversarial korrigiert)
> **Created**: 2026-07-14

## Symptom

Die privilegierten Workflows verwerfen den geprueften Lockfile und loesen alle Abhaengigkeiten frisch auf, waehrend sie Release-, OIDC- und Attestation-Rechte halten. Eine kompromittierte, neu aufgeloeste Patch-Version innerhalb der Semver-Range (oder ein verschobener Action-Tag) kann Release-Bytes veraendern, die anschliessend attestiert und in den Community Store publiziert werden.

## Root Cause

- `.github/workflows/release.yml:30-33`: `rm -f package-lock.json`, `rm -rf node_modules`, `npm install --no-audit --no-fund` (mit Lifecycle-Skripten, ohne `--ignore-scripts`), `npm install @rollup/rollup-linux-x64-gnu --no-audit --no-fund --no-save` (ohne Versionspin). Alles im SELBEN Job, der `contents/id-token/attestations: write` haelt (`:14-17`).
- `.github/workflows/sync-public.yml:24-27` und `.github/workflows/deploy-pages.yml:34-38`: gleiches `rm package-lock.json` + `npm install`-Muster.
- Kein `persist-credentials: false` am release.yml-Checkout -> der `GITHUB_TOKEN` mit `contents: write` liegt im `.git/config` und ist fuer jedes Install-Skript lesbar (vom Audit uebersehener Eskalationspfad: ein postinstall kann Token exfiltrieren und pushen; im selben Job ist auch die OIDC-Env lesbar und kann eine Provenance-Signatur minten).
- Alle Actions sind Tag-gepinnt (`actions/checkout@v4`, `setup-node@v4`, `attest-build-provenance@v2`, `softprops/action-gh-release@v2` mit `contents: write`), nicht SHA-gepinnt.

## Warum nicht High

`release.yml` ist nur `workflow_dispatch`, `sync-public.yml`/`deploy-pages.yml` nur `push: main`. KEIN Fork-PR-Pfad erreicht die privilegierten Jobs, der Trigger ist maintainer-only. Der realistische Vektor ist ein Supply-Chain-Kompromiss einer transitiven Dependency, der genau beim Maintainer-Release gezogen wird, weil der Lockfile in dem Moment verworfen wird. Likelihood moderat, Impact hoch -> Medium.

## Wichtig: npm ci funktioniert hier

Die alte `rm package-lock.json`-Begruendung (macOS-erzeugter Lockfile pinnte darwin-Rollup-Binaries, `npm ci` scheiterte auf Linux) ist stale:

- Der aktuelle Lockfile ist `lockfileVersion: 3` und fuehrt alle 25 Rollup-Plattform-Eintraege als `"optional": true` (plattformuebergreifend).
- Seit `c06253bc` zeigen alle 935 resolved-URLs auf `registry.npmjs.org` (kein E401 mehr im Public-Sync).
- `perf-budget.yml` (`npm ci`) und `security-audit.yml` (`npm ci --ignore-scripts`) nutzen es bereits erfolgreich.
- `npm ci --ignore-scripts --dry-run` laeuft sauber gegen den aktuellen Lockfile.

Nuance: Wegen `.npmrc` `omit=optional` installiert auch `npm ci` die Rollup-Plattform-Binaries nicht automatisch. Der explizite `npm install @rollup/...`-Schritt bleibt noetig, muss aber auf die Lockfile-Version gepinnt werden.

## Fix

1. In `release.yml`, `sync-public.yml`, `deploy-pages.yml` das `rm -f package-lock.json && npm install` durch `npm ci --ignore-scripts` ersetzen.
2. Den Rollup-Schritt auf die Lockfile-Version pinnen: `npm install @rollup/rollup-linux-x64-gnu@<lockfile-version> --no-save --ignore-scripts`.
3. `persist-credentials: false` am Checkout aller drei Workflows setzen.
4. Actions auf vollstaendige Commit-SHAs pinnen (Dependabot pflegt die Refs weiter).
5. Optional (groesser, nicht Teil dieses Fixes): Build und Publish in `release.yml` in getrennte Jobs legen (Build ohne Token-Rechte, Publish uebernimmt nur die Artefakte).

## Verifikation

- `npm ci --ignore-scripts` lokal gegen den aktuellen Lockfile gruen (bereits geprueft).
- Ein Release-Testlauf ueber `workflow_dispatch` auf dem privaten `vault-operator-dev`-Kanal, bevor die Aenderung Public-Releases faehrt.

## Kontext

Codex-Audit 2026-07-14 H-3, adversarialer Refute-Pruefer (CONFIRMED Mechanik, High -> Medium; Attestation ist nicht wertlos, sie liefert Provenance und wuerde Manipulation ausserhalb des Runs erkennen). Verwandt: EPIC-28 (Plugin Hardening), AUDIT-034 (CI-Workflow-Haertung offen).
