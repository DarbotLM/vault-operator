# ADR-146: Provider-Resilienz-Schicht (Fehlerklassifikation, Retry, Rate-Limit, Circuit-Breaker)

> **Status**: Proposed
> **Datum**: 2026-07-02
> **Epic**: EPIC-41
> **Items**: IMP-41-01-01, IMP-41-02-03, IMP-41-03-02
> **Bezug**: ADR-111 (Cache-Capability-Tabelle), ADR-120 (Tier-Routing)

## Kontext

Provider-Fehlerbehandlung ist heute auf AgentTask verteilt und regex-basiert: 429-Detection per `/rate.?limit|429/i`, Context-Overflow per Message-Regex, kein 5xx/Netzwerk-Retry, kein Retry-After-Parsing, Rate-Limiting als globaler `setTimeout`, keine Provider-Gesundheitsverfolgung. Hilfs-Calls (Condensing, FastPath-Planner, Advisor, Subtasks) laufen an allen Guards vorbei. Transiente Fehler töten Tasks, die ein einziger Retry gerettet hätte.

## Entscheidung

Eine Resilienz-Schicht im API-Layer (`src/api/`), unterhalb aller Call-Sites, bestehend aus drei komponierbaren Modulen:

1. **Fehlerklassifikation** (`retry.ts`): `classifyProviderError(err)` mit strukturierter Erkennung (SDK-Error-Typen, HTTP-Status, Header) vor Regex-Fallback. Klassen: rate-limit, overloaded, server, network, context-overflow, auth, client, abort, unknown.
2. **Retry mit Retry-After**: retryable = rate-limit/overloaded/server/network; Backoff = Retry-After-Header (geclamped) sonst exponential ab 2s mit Jitter, max 4 Versuche, abort-aware.
3. **Token-Bucket-RateLimiter** (`RequestRateLimiter.ts`) pro (providerType, modelId), eingehängt im ApiHandler-Wrapper, damit ALLE Call-Sites (Loop, Helper, Subtask, FastPath) durchlaufen. Adaptive Drosselung nach 429.
4. **Circuit-Breaker** (`ProviderHealth.ts`) pro providerType (closed/open/half-open), optionale Tier-Fallback-Kette (opt-in Setting, Default aus).

Einhängepunkt ist ein Wrapper um `ApiHandler.createMessage` in `buildApiHandler` (Decorator), NICHT die Provider-Klassen selbst; die bleiben resilienz-frei.

## Alternativen

- **A: SDK-Retries aktivieren (Anthropic maxRetries).** Pro: null Eigencode. Contra: deckt nur Anthropic-SDK ab; Bedrock/Node-https/Copilot/ChatGPT-OAuth gehen leer aus; kein Rate-Limiter, kein Breaker; Doppel-Retry-Gefahr mit eigener Schicht. Teilweise übernommen: SDK-Retries bleiben AUS, eine Schicht für alle.
- **B: Resilienz je Provider-Klasse.** Pro: provider-spezifische Feinheiten. Contra: 6x dupliziert, Drift garantiert. Verworfen.
- **C: Externe Lib (cockatiel, p-retry).** Pro: erprobt. Contra: Bundle-Size, Review-Bot-Prüfaufwand, wir brauchen nur einen schmalen Ausschnitt. Verworfen.
- **D (gewählt): eigene schmale Schicht als Decorator.** Pro: ein Einhängepunkt, alle Call-Sites, testbar, kein Bundle-Zuwachs. Contra: Eigenwartung der Klassifikationstabelle.

## Konsequenzen

- AgentTask verliert beide Regex-Detektionen; der Emergency-Condense-Pfad wird über die Klasse `context-overflow` getriggert (Verhalten identisch, Erkennung robuster).
- Provider-Klassen müssen geworfene Fehler mit Status/Headers anreichern, wo SDKs das nicht tun (Node-https-Pfade).
- Das bestehende `rateLimitMs`-Setting wird auf den Bucket gemappt; keine Settings-Migration nötig.
- Der Breaker macht Provider-Ausfälle in Sekunden sichtbar statt nach Timeout-Kaskaden.
- Risiko Doppel-Retry (Schicht + künftige SDK-Defaults): SDK-Retries werden explizit auf 0 gepinnt.
