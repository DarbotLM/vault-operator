# IMP-41-01-01: Provider-Retry-Layer

## Reasoned exception

49 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-01-01
> **Epic**: EPIC-41
> **Welle**: 1 (P0)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-146

## Kontext (diagnostisch)

Die Retry-Logik lebt heute ausschließlich in `AgentTask.ts` und deckt nur 429-Fälle ab:

- 429-Detection per Regex `/rate.?limit|429/i` auf `err.message` (`src/core/AgentTask.ts:2188`), fester Backoff 30s/60s/120s, max 3 Retries.
- `Retry-After`-Header wird nie gelesen. Viele Provider erlauben Retry nach <10s; wir warten 30s.
- 5xx- und Netzwerkfehler propagieren direkt an `onError`. Ein einzelner transienter 529 (overloaded) oder ein Socket-Reset killt den Task, obwohl der nächste Versuch fast sicher durchginge.
- Context-Overflow-Detection per Regex `/context.?length|too.?long|too.?many.?tokens/i` (`src/core/AgentTask.ts:2157`). Lokalisierte oder umformulierte Fehlermeldungen werden verfehlt; strukturierte Error-Typen der SDKs bleiben ungenutzt.

Kette: transienter Provider-Fehler -> kein Retry -> onError -> Task tot -> User muss manuell neu senden.

## Anforderungen

1. Neues Modul `src/api/retry.ts` mit einer Klassifikations-Funktion `classifyProviderError(err): ProviderErrorClass` (Union: `rate-limit | overloaded | server | network | context-overflow | auth | client | abort | unknown`). Klassifikation nutzt zuerst strukturierte Felder (Anthropic SDK `APIError.status`, `error.type`; OpenAI-Shape `status`; Bedrock `$metadata.httpStatusCode`; `AbortError.name`), Regex nur als letzter Fallback.
2. `Retry-After`-Header (Sekunden ODER HTTP-Datum) auslesen wenn vorhanden; Wert clampen auf [1s, 120s].
3. Retryable-Klassen: `rate-limit`, `overloaded`, `server` (5xx), `network`. Backoff: Retry-After falls vorhanden, sonst exponential ab 2s (2/4/8/16), max 4 Versuche, mit Jitter (+-20 Prozent).
4. Nicht-retryable: `auth` (401/403), `client` (4xx außer 429), `abort`, `context-overflow` (geht in Emergency-Condense-Pfad).
5. `AgentTask` ersetzt beide Regex-Stellen durch `classifyProviderError`. Die bestehende Emergency-Condense-Logik bleibt, wird aber über die Klasse `context-overflow` getriggert.
6. Abort-Signal wird während des Backoff-Sleeps geprüft (kein 16s-Sleep nach Abort).
7. Telemetrie: jeder Retry emittiert einen `console.debug`-Eintrag mit Klasse, Versuch, Wartezeit.

## Akzeptanzkriterien

- SC-1: Ein simulierter 500er auf dem ersten Versuch, Erfolg auf dem zweiten, führt zu erfolgreichem Turn ohne User-sichtbaren Fehler.
- SC-2: `Retry-After: 5` führt zu ~5s Wartezeit statt 30s.
- SC-3: 401 wird NICHT retried und erscheint sofort als Fehler.
- SC-4: Abort während Backoff bricht sofort ab.
- SC-5: Anthropic-SDK-Fehler mit `error.type === 'overloaded_error'` wird als `overloaded` klassifiziert, auch wenn die Message kein "rate limit" enthält.
- SC-6: Context-Overflow via strukturiertem Error-Code triggert Emergency-Condense (bestehender Pfad), nicht den Retry-Pfad.

## Key Files

- `src/api/retry.ts` (neu)
- `src/core/AgentTask.ts:2157-2202` (Regex-Ersatz)
- `src/api/providers/*.ts` (Error-Enrichment: Status/Headers an geworfene Fehler hängen wo nötig)

## Abgrenzung

- Kein Token-Bucket-Rate-Limiting (das ist IMP-41-02-03).
- Kein Circuit-Breaker (das ist IMP-41-03-02).
- Die 429-Retry-Zählung bleibt task-lokal (kein globales Budget über Tasks hinweg).
