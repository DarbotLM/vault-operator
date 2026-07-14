# IMP-41-03-02: Circuit-Breaker pro Provider mit optionaler Fallback-Kette

## Reasoned exception

40 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-03-02
> **Epic**: EPIC-41
> **Welle**: 3 (P2)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-146
> **Depends-on**: IMP-41-01-01 (Fehlerklassifikation)

## Kontext (diagnostisch)

Es gibt keine Provider-Gesundheitsverfolgung. Ist ein Provider down (Ausfall, abgelaufener Key, Quota erschöpft), schlägt jeder Request einzeln fehl, jeweils nach vollem Retry-Zyklus. Multi-Model-Setups (EPIC-26 Advisor, Helper-Model, Subagent-Tiers) haben konfigurierte Alternativen, nutzen sie aber nie automatisch.

## Anforderungen

1. Neues Modul `src/api/ProviderHealth.ts`: Zustand pro `providerType` (`closed | open | half-open`). Öffnet nach 3 aufeinanderfolgenden nicht-retryablen Fehlschlägen oder erschöpften Retry-Zyklen binnen 2 Minuten. Half-open nach 60s: ein Probe-Request erlaubt; Erfolg schließt, Fehlschlag öffnet erneut.
2. Bei offenem Breaker: Requests scheitern SOFORT mit klarer Fehlermeldung ("Provider X ist derzeit nicht erreichbar, nächster Versuch in Ns") statt Timeout-Kaskade.
3. **Fallback-Kette (opt-in, Setting `advancedApi.providerFallbackEnabled`, Default aus):** Ist der Breaker des Ziel-Providers offen und ein anderes ENABLED Modell desselben Tiers (tierResolution) auf einem gesunden Provider konfiguriert, wird der Request dorthin umgeleitet. Die UI zeigt den Wechsel als Notice; Kosten-Attribution läuft über das tatsächlich genutzte Modell (usageByModel-Pfad existiert).
4. Breaker-Zustand ist prozess-lokal, kein Persist.
5. Abort/`auth`-Fehler zählen NICHT als Breaker-Signal (Auth ist ein Konfigurationsproblem, kein Ausfall; öffnet einen eigenen "auth-broken"-Hinweis in der UI).

## Akzeptanzkriterien

- SC-1: Drei fehlgeschlagene Retry-Zyklen öffnen den Breaker; der vierte Request scheitert in <50ms ohne Netzwerk-Call.
- SC-2: Nach 60s lässt half-open genau einen Probe durch; Erfolg normalisiert.
- SC-3: Mit aktiviertem Fallback und totem Primär-Provider läuft der Turn über das Tier-Alternativ-Modell; Kosten werden dem tatsächlichen Modell zugerechnet.
- SC-4: Mit deaktiviertem Fallback (Default) ändert sich außer der schnelleren Fehlermeldung nichts.
- SC-5: 401 öffnet den Breaker nicht.

## Key Files

- `src/api/ProviderHealth.ts` (neu)
- `src/api/index.ts` (Wrapper-Integration)
- `src/core/routing/tierResolution.ts` (Tier-Lookup für Fallback)
- `src/types/settings.ts`, Settings-UI

## Abgrenzung

- Kein automatischer Key-Rotationsmechanismus.
- Kein Fallback mid-stream (nur vor Request-Start).
