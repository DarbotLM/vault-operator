# ADR-151: FastPath-Trust-Stufen

> **Status**: Proposed
> **Datum**: 2026-07-02
> **Epic**: EPIC-41
> **Items**: IMP-41-02-05
> **Bezug**: ADR-061 (FastPath), ADR-058 (Recipe-Promotion), AUDIT-034 H-3/M-9 (Pipeline-Gates)

## Kontext

FastPath-Dispatches (`opts.source='fastpath'`) umgehen Mode-Gate und Subagent-Allowlist. Die Trust-Annahme "Recipes sind user-authored" stimmt nicht: der Trigger akzeptiert `source === 'learned'` (maschinen-promotete Recipes, ADR-058 Gate 3). Heute begrenzen die Stage-Whitelists den Schaden auf Read-Tools; mit Write-Recipes oder Marketplace-Recipes (EPIC-31) würde der Bypass zur Lücke.

## Entscheidung

Explizites Trust-Level am Pipeline-Dispatch: `trust: 'user' | 'learned'`. Nur `user` (explizit user-authored, builtin) behält den Gate-Bypass; `learned` durchläuft Mode-Gate und Allowlist wie Model-Picks. Der FastPath-Trigger leitet das Level aus `recipe.source` ab. Gefilterte Planner-Halluzinationen werden geloggt statt still verworfen.

## Alternativen

- **A: Status quo (Whitelists reichen).** Contra: implizites Vertrauen bricht bei der ersten FastPath-Erweiterung; Sicherheitsentscheidungen gehören explizit gemacht. Verworfen.
- **B: FastPath für learned Recipes ganz sperren.** Contra: wirft den Kern-Nutzen (gelernte Read-Sequenzen beschleunigen) weg; Read-Tools passieren den Mode-Gate ohnehin. Verworfen.
- **C (gewählt): Trust-Stufen mit Gate-Durchlauf für learned.** Pro: kein Funktionsverlust heute, korrektes Modell für morgen.

## Konsequenzen

- Verhaltensneutral für alle heutigen learned-Read-Recipes (Reads sind in jedem Mode erlaubt).
- Marketplace-Recipes (EPIC-31) erhalten mit `learned` einen sicheren Default.
- Die Debug-Sichtbarkeit gefilterter Halluzinationen macht gebrochene Recipes diagnostizierbar.
