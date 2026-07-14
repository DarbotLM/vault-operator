# FIX-05-02-06: EsbuildWasmManager loest npm-Pakete via latest auf (TOFU ohne Pinning)

> **Item**: FIX-05-02-06
> **Epic**: EPIC-05
> **Refs**: FIX-05-02-01, Codex-Audit 2026-07-14 M-8
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Schwere**: Medium
> **Created**: 2026-07-14

## Symptom

`evaluate_expression`/`run_skill_script` erlauben dem Modell, npm-Pakete als `dependencies` anzugeben. Der Sandbox-Bundler laedt diese Pakete in der aktuellsten Version vom CDN und vertraut dem ersten Download bedingungslos. Ein kompromittiertes Paket (boeser Maintainer, Registry- oder CDN-Pfad) wird beim ersten Einsatz akzeptiert und im Sandbox-Code ausgefuehrt, ohne Freigabekarte.

## Root Cause

- `resolvePackageVersion` fragt `https://registry.npmjs.org/<name>/latest` und nimmt die gerade aktuelle Version (`EsbuildWasmManager.ts:404`). Kein Lockfile, kein Pinning.
- `verifyPackageIntegrity` ist reines Trust-On-First-Use: `:441` vertraut dem ersten Download und speichert dessen Hash, `:453` re-trustet bei Versionswechsel automatisch mit neuem Hash. Nur bei gleicher Version wird verglichen. Sub-Dependencies laufen ganz ohne Version.
- Die Paketnamen kommen aus dem LLM-Tool-Call (`EvaluateExpressionTool.ts` `dependencies?: string[]`), sind also prompt-injizierbar. `isWriteOperation=false` -> keine Freigabekarte, nur eine `new Notice`.

Blast-Radius: der Sandbox-Code laeuft im iframe (opaque origin), hat aber die Host-Bridge mit `ctx.vault` (read/write/list) und `ctx.requestUrl`. Ein manipuliertes Paket kann ueber die Bridge Vault-Inhalte lesen und schreiben.

## Fix (umgesetzt 2026-07-14)

Kern-Haertung gegen den `latest`-Drift-Vektor, self-contained im Download-Pfad:

1. **Version-Pinning statt `latest`-Folgen.** `ensurePackage` liest bei bereits gepinntem Paket die Version aus dem Hash-Manifest und fordert GENAU diese Version vom CDN an, statt jedes Mal `latest` frisch aufzuloesen. Ein verschobenes `latest` (kompromittierte neu publizierte Version) wird nie mehr automatisch gezogen.
2. **Kein stiller Auto-Re-Trust bei Versionswechsel.** `verifyPackageIntegrity` wirft jetzt bei abweichender Version einen Fehler (Supply-Chain-Guard) statt den neuen Hash automatisch zu uebernehmen; ein Upgrade ist ein bewusster Akt (Manifest-Eintrag loeschen).
3. Same-Version-Tamper wird weiterhin per SHA-256-Vergleich abgelehnt.

## Follow-up (bewusst deferred, groesser)

- Registry-`dist.integrity` (SRI) direkt gegen den Download pruefen: nicht trivial, weil esm.sh/jsdelivr transformierten/gebuendelten Code liefern, nicht den Tarball, auf den sich `dist.integrity` bezieht. Sauber nur mit Tarball-Download + Extraktion (Architektur-Aenderung des Download-Pfads).
- In-Chat-Freigabekarte fuer den Erst-Download (statt der bestehenden `new Notice`): braucht die UI-Approval-Pipeline (onApprovalRequired) in EsbuildWasmManager verdrahtet. Als eigenes Item einzuplanen.

## Regression tests

`src/core/sandbox/__tests__/EsbuildWasmManager.integrity.test.ts`: pinnt Hash+Version beim Erst-Use; akzeptiert identischen Re-Download; lehnt einen stillen Versions-Upgrade ab (Pin bleibt unangetastet); lehnt getamperten Inhalt an der gepinnten Version ab.

## Kontext

Codex-Audit 2026-07-14 M-8, adversarialer Refute-Pruefer (CONFIRMED). Verwandt: FIX-05-02-01 (sandbox integrity hashes), No-silent-asset-install-Policy.
