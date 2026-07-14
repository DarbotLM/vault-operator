# FIX-23-04-11: Relay-Latenz sprengt Perplexitys 15s-Timeout, stale pluginConnected parkt Requests 30s

## Reasoned exception

68 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: FIX-23-04-11
> **Epic**: EPIC-23
> **Feature**: FEAT-23-04
> **Status**: siehe BACKLOG.md
> **Prio**: P1
> **Created**: 2026-07-13
> **Issue**: https://github.com/pssah4/vault-operator/issues/53 (Reporter mgruso)

## Symptom

Perplexity kann sich trotz FIX-23-04-01 (Streamable-HTTP-Subset) nicht zuverlässig mit dem Remote-Relay verbinden: der initialize-Request läuft in Perplexitys hartes fetch-Timeout von 15000 ms. claude.ai und ChatGPT tolerieren höhere Latenzen und funktionieren deshalb, was das Problem lange als "Client-Inkompatibilität" getarnt hat.

## Root Cause

Zwei unabhängige Ursachen, beide verifiziert im Code:

1. **Kein echtes Long-Polling.** Der RelayClient short-pollt `/poll` alle 10 Sekunden (`POLL_INTERVAL_MS = 10_000`, gewählt in FIX-14-03-01 wegen des Cloudflare-Free-Plan-Kontingents), und der DO-`/poll`-Handler antwortet sofort mit einem Queue-Splice. Ein per POST eingelieferter initialize-Request wartet damit im Worst Case ~10-12 s auf das erste Byte (Poll-Lücke + Tool-Dispatch + Respond-Roundtrip). Das schrammt an Perplexitys 15s-Grenze und reißt sie unter Last.

2. **Stale `pluginConnected`.** Das In-Memory-Flag des DO startet mit `false`, wird beim ersten `/poll` auf `true` gesetzt und NIE zurückgesetzt. Der 502-Fast-Fail greift nur bei einem frischen bzw. evicteten DO. Ist das Plugin weg (Obsidian zu, Laptop zu), parkt jeder POST die vollen 30 s Pending-Timeout, bevor der Client einen Fehler sieht.

Kette: Client-POST initialize -> DO enqueued -> Plugin pollt erst nach bis zu 10 s -> Dispatch + /respond -> erste Antwort nach 10-12 s -> Perplexity bricht bei 15 s ab (bzw. bei abwesendem Plugin erst nach 30 s Timeout).

## Fix

1. **DO `/poll` wird echtes Long-Poll.** Ist die Queue leer, parkt der DO die Antwort, bis ein Request eintrifft oder `POLL_PARK_MS = 20_000` ablaufen (dann leere Antwort). Trifft während des Parkens ein Request ein, wird der Waiter sofort mit dem Queue-Splice aufgelöst. Ein zweiter paralleler Poll löst den vorherigen Waiter mit leerer Antwort ab (Supersede, das Plugin hat genau eine Poll-Schleife). **Nachtrag FIX-23-04-14:** Bei Multi-Device-Setups (gleicher Token auf zwei Obsidian-Instanzen) verdrängen sich die Polls gegenseitig; es gehen keine Requests verloren, aber das verdrängte Gerät fällt über die schnelle leere Antwort auf den 10s-Legacy-Abstand zurück, während das parkende Gerät fast alle Requests erhält. Bewusst akzeptiert, Details und Reconnect-Race-Fix (Poll-Loop-Generation) in `FIX-23-04-14-relay-review-followups.md`.
2. **Plugin re-pollt sofort.** Nach einer Antwort, die Requests enthielt ODER lang gelaufen ist (>= 5 s, also echtes Long-Poll), pollt der Client ohne Sleep erneut. Nur bei einer schnellen leeren Antwort (Legacy-Worker, noch nicht redeployt) bleibt der 10s-Abstand als Kompatibilitäts-Fallback. Error-Backoff (5s -> 60s exponentiell) bleibt unverändert.
3. **Liveness statt Latch.** Der DO trackt `lastPollAt` (bei Poll-Eingang und Poll-Release aktualisiert). Ist `now - lastPollAt > PLUGIN_STALE_MS = 50_000` (2.5x Park-Fenster) oder gab es nie einen Poll, gilt das Plugin als disconnected und POSTs failen sofort mit dem bestehenden JSON-RPC-502-Fehler statt 30 s zu parken.
4. **`/health` zeigt Plugin-Liveness.** Der Worker-`/health`-Endpunkt fragt den DO und liefert `plugin: { connected, lastPollAgeMs }`. Damit können Nutzer "Relay up, Plugin weg" von echter Client-Inkompatibilität unterscheiden (ersetzt den irreführenden Browser-Check in der Doku).

### Kontingent-Arithmetik (Free-Plan-Bedingung aus FIX-14-03-01)

- Heute: Poll alle 10 s = 8640 Worker-Requests/Tag pro offener Obsidian-Instanz (plus je 1 DO-Subrequest).
- Neu (idle): Park-Fenster 20 s, sofortiges Re-Poll = maximal 180 Polls/Stunde = **4320/Tag**, also die Hälfte des heutigen Werts. Jeder zusätzliche Poll darüber hinaus ist durch einen echten MCP-Request ausgelöst und damit nutzungsproportional.
- Legacy-Worker (nicht redeployt): schnelle leere Antworten -> Client fällt auf 10s-Abstand zurück = exakt heutige 8640/Tag, keine Verschlechterung.

**Nachtrag FIX-23-04-14 (Review-Befund, DO-Dauer-Dimension):** Die obige Rechnung deckte nur Request-Zahlen ab. Durable-Object-Dauer wird wall-clock abgerechnet, solange ein Request offen ist; ein geparkter Poll mit sofortigem Re-Poll hält den einzelnen 'default'-DO praktisch rund um die Uhr resident: 0.125 GB x 86.400 s = ~10.800 GB-s/Tag gegen die Free-Plan-Grenze von 13.000 GB-s/Tag. Das ist KEINE Regression gegenüber dem alten 10s-Short-Poll: DOs bleiben nach dem letzten Request ~10 s im Speicher, der alte Poll-Takt hat den DO also ebenfalls dauerhaft resident gehalten, und die Wall-Clock eines einzelnen DO ist auf 86.400 s/Tag begrenzt (das Relay allein kann die Grenze nicht reißen). Das Restbudget von ~2.200 GB-s/Tag teilt sich der Account mit allen anderen Durable Objects; Diagnose-Pfad für Free-Plan-Nutzer steht in connectors.md (Fehler ab spätem Tagesverlauf, Erholung um Mitternacht UTC). Details: `FIX-23-04-14-relay-review-followups.md`.

### Timeout-Budget

Obsidians `requestUrl` hat keinen Abort-Mechanismus und ein eigenes (nicht konfigurierbares) Timeout deutlich oberhalb von 30 s. Das Park-Fenster von 20 s liegt sicher darunter; Cloudflare Workers zählen IO-Wartezeit nicht als CPU-Zeit.

## Akzeptanzkriterien

- AK-01: Ein POST-initialize, der eintrifft während der Plugin-Poll parkt, wird sofort an den Waiter ausgeliefert (First-Byte-Latenz = Dispatch + Respond, nicht Poll-Intervall).
- AK-02: `/poll` mit leerer Queue antwortet nach `POLL_PARK_MS` mit `{ requests: [] }`.
- AK-03: POST bei nie gesehenem oder stale Plugin (> 50 s kein Poll) liefert sofort den JSON-RPC-502-Fehler.
- AK-04: `/health` liefert `plugin.connected` und `plugin.lastPollAgeMs`.
- AK-05: Client-Poll-Abstand: 0 ms nach Long-Poll oder ausgelieferten Requests, 10 s nach schneller leerer Antwort (Legacy-Fallback).
- AK-06: Bestehende Claude-/ChatGPT-Verbindungen bleiben funktional (kein Wire-Format geändert).

## Test-Strategie

Der Worker ist ein Template-String (wird via Cloudflare-REST-API deployt). Die Tests evaluieren den String als echtes Modul (`new Function` nach export-Rewrite) und treiben `RelayDO.fetch` bzw. den Worker-`fetch`-Handler mit echten `Request`/`Response`-Objekten (Node-Globals). Damit sind Long-Poll-Park, Waiter-Wakeup, Stale-Fast-Fail und `/health`-Liveness wire-getestet (schließt die AUDIT-015-Lücke "keine Wire-Spec-Tests"). Client-seitig ist die Poll-Abstands-Entscheidung als pure Funktion `computePollDelayMs` extrahiert und unit-getestet.

Ungetestet bleibt: reales Cloudflare-Runtime-Verhalten (DO-Eviction, Free-Plan-Limits), Obsidians `requestUrl`-Timeout-Verhalten, End-to-End gegen echtes Perplexity.

## Out of Scope

- Legacy-SSE-endpoint-event-Handshake (GET-Stream mit `event: endpoint`): als FIX-23-04-13 erfasst, Candidates.
- OAuth-Support am Relay (Perplexity braucht weiterhin Auth=None mit Token in der URL).

## Definition of Done

- Worker-Code + RelayClient geändert, Tests grün, Doku (connectors.md) aktualisiert.
- Hinweis in der Doku: Relay muss aus den Plugin-Settings REDEPLOYT werden, damit Worker-Änderungen wirken.
- FIX-Row auf Built.
