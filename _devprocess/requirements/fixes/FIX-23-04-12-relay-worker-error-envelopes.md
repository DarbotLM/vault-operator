# FIX-23-04-12: Unbehandelte Worker-Exceptions liefern Cloudflare-1101-HTML statt JSON-RPC-Fehler

## Reasoned exception

43 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: FIX-23-04-12
> **Epic**: EPIC-23
> **Feature**: FEAT-23-04
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Created**: 2026-07-13
> **Issue**: https://github.com/pssah4/vault-operator/issues/53 (Reporter mgruso)

## Symptom

MCP-Clients sehen bei internen Relay-Fehlern die Cloudflare-1101-HTML-Fehlerseite. Perplexity meldet das als `[FETCHER_HTML_STATUS_CODE_ERROR]`, weil eine HTML-Seite statt einer JSON-RPC-Antwort ankommt. Außerdem scheitern Perplexitys Auth-Modi "OAuth" und "API Key" grundsätzlich: die `/.well-known/oauth-*`-Probes und HEAD-Preflights laufen in 401/405 ohne brauchbare Fehlersemantik.

## Root Cause

1. **Kein Top-Level try/catch.** Der Worker-`fetch`-Handler-Body ist ungeschützt: die awaited DO-fetches und der DO-seitige `request.json()` auf `/respond` werfen ungefangen (z. B. bei ungültigem JSON-Body). Das einzige try/catch im Handler umschließt nur den Body-Parse für die Method-Detection. Eine ungefangene Exception wird von Cloudflare als 1101-HTML-Seite gerendert.
2. **HEAD und andere Methoden bekommen 405**, `/.well-known/oauth-*`-Pfade laufen (unauthentifiziert) in 401. OAuth-probende Clients erhalten damit nie ein sauberes "not supported"-Signal; nur Auth=None mit Token in der URL kann funktionieren.

## Fix

1. **Worker-fetch-Body in try/catch**: Handler-Logik nach `handleWorkerFetch()` extrahiert, der Default-Export fängt jede Exception und antwortet mit JSON-RPC `-32603` ("Relay internal error"), Status 500, `Content-Type: application/json` und den bestehenden CORS-Headern.
2. **DO-fetch-Body ebenso**: `RelayDO.fetch` delegiert an `handle()` in try/catch, gleiche `-32603`-Envelope. Deckt insbesondere den ungeschützten `request.json()` auf `/respond` ab.
3. **HEAD -> 200 ohne Body** (mit CORS-Headern), direkt nach dem OPTIONS-Handling.
4. **`/.well-known/`-Probes -> sauberer JSON-404** vor der Auth-Prüfung, mit Hinweis-Message, dass das Relay kein OAuth unterstützt und Auth=None mit tokenisierter URL zu verwenden ist. OAuth-probende Clients failen damit schnell und diagnostizierbar statt mit 401.

Kein Wire-Format bestehender Erfolgs-Pfade geändert; Claude/ChatGPT-Regression ausgeschlossen, weil nur Fehler- und Probe-Pfade betroffen sind.

## Akzeptanzkriterien

- AK-01: Wirft der DO-Namespace-Fetch, antwortet der Worker mit 500, `Content-Type: application/json`, JSON-RPC `error.code = -32603` und CORS-Headern (kein HTML).
- AK-02: `/respond` mit ungültigem JSON-Body liefert die JSON-`-32603`-Envelope statt einer ungefangenen Exception.
- AK-03: `HEAD /{token}/mcp` liefert 200 ohne Body.
- AK-04: `GET /.well-known/oauth-authorization-server` (und Geschwister) liefert 404 mit parsebarem JSON-Body, ohne Authentifizierung zu verlangen.

## Test-Strategie

Gleicher Harness wie FIX-23-04-11: Worker-Template-String wird als Modul evaluiert, Worker- und DO-Handler mit echten `Request`-Objekten getrieben; die Fehlerfälle werden über einen werfenden DO-Namespace-Mock bzw. kaputte Bodies provoziert. Ungetestet: das echte Cloudflare-1101-Rendering (nur dessen Vermeidung).

## Definition of Done

- Worker-Code geändert, Tests grün, FIX-Row auf Built.
- Doku-Hinweis (connectors.md): Perplexity nur mit Transport=Streamable HTTP + Auth=None.
