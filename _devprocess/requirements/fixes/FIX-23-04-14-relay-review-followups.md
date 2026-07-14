# FIX-23-04-14: Review-Follow-ups Relay-Long-Poll (Quota-Dauer, /health-Auth-Gate, CORS-Scope, Poll-Loop-Generation)

## Reasoned exception

67 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: FIX-23-04-14
> **Epic**: EPIC-23
> **Feature**: FEAT-23-04
> **Status**: siehe BACKLOG.md
> **Prio**: P2
> **Created**: 2026-07-13
> **Issue**: https://github.com/pssah4/vault-operator/issues/53 (Follow-up eines adversarialen Reviews auf FIX-23-04-11/-12)

## Symptom

Ein adversariales Review des FIX-23-04-11/-12-Diffs fand ein Medium- und fünf Low-Befunde:

1. **(Medium)** Die Kontingent-Arithmetik in Spec und Code-Kommentar rechnete nur mit Request-Zahlen. Durable-Object-Dauer wird aber wall-clock abgerechnet, solange ein Request offen ist; das Long-Poll-Parken hält den DO praktisch 24/7 resident.
2. **(Low)** `/health` machte pro unauthentifiziertem Hit einen DO-Subrequest. Jeder, der die Worker-URL kennt (sie steht in jedem verbundenen AI-Client), konnte damit das Free-Plan-DO-Request-Kontingent (100k/Tag) verbrennen und einen Relay-Ausfall bis Mitternacht UTC erzwingen.
3. **(Low)** Der Top-Level-Catch und der globale HEAD-Handler lieferten MCP-CORS-Header auch für die Plugin-Endpunkte `/poll` und `/respond`, entgegen der dokumentierten H-6-Invariante ("CORS restricted per endpoint").
4. **(Low)** Reconnect-Race: `RelayClient.disconnect()` kann ein inflight `requestUrl` nicht abbrechen. Ein `connect()` innerhalb des Park-Fensters startete eine zweite Poll-Schleife; wenn der alte Poll auflöste, lief die alte Schleife weiter (`this.polling` war durch den neuen connect wieder true) und beide Schleifen verdrängten sich am DO dauerhaft gegenseitig. Das Race existierte schon vorher, das 20s-Park-Fenster verdoppelte aber das Zeitfenster.
5. **(Low)** Der Supersede-Pfad (Doppel-Poll löst geparkten Poll ab) hatte keinen Wire-Test.
6. **(Low)** Der Health-Gate-Loop im Round-Trip-Test lief nach 50 fehlgeschlagenen Versuchen stumm weiter und ließ Flakes als verwirrende 502/Timeout-Fehler an anderer Stelle erscheinen.

## Root Cause

- Zu 1: Die FIX-23-04-11-Risikoanalyse hat die DO-Dauer-Dimension schlicht nicht betrachtet (Workers-CPU-Billing und DO-Duration-Billing verwechselt).
- Zu 2: `/health` wurde in FIX-23-04-11 von statisch auf DO-Probe umgestellt, ohne die neue unauthentifizierte Quota-Exposition zu bewerten.
- Zu 3: `relayInternalError(MCP_CORS_HEADERS)` und der HEAD-Handler laufen vor dem Pfad-Routing, kannten den Pfad also nicht.
- Zu 4: Die Poll-Schleife identifizierte sich nur über die geteilten Flags `polling`/`shouldReconnect`, die ein neuer `connect()` wieder auf true setzt.

## Fix

1. **Quota-Arithmetik korrigiert (Doku).** DO-Dauer: 0.125 GB x 86.400 s = ~10.800 GB-s/Tag gegen die Free-Plan-Grenze von 13.000 GB-s/Tag. Wichtige Einordnung: KEINE Regression, denn DOs bleiben nach dem letzten Request ~10 s im Speicher, der alte 10s-Short-Poll hat den DO also ebenfalls dauerhaft resident gehalten; die Wall-Clock eines einzelnen DO ist auf 86.400 s/Tag begrenzt, das Relay allein kann die Grenze nicht überschreiten. Restrisiko (mit anderen DOs auf demselben Account geteiltes Budget) dokumentiert in Code-Kommentar, FIX-23-04-11-Spec und connectors.md (Diagnose-Pfad: Fehler ab spätem Tagesverlauf, Erholung um Mitternacht UTC). Eine adaptive Idle-Absenkung wurde bewusst verworfen: jedes Idle-Intervall oberhalb der ~10s-DO-Verweildauer spart erst dann Dauer, wenn es die 50s-Stale-Schwelle bzw. die Issue-53-Latenz wieder reißt, und der erste Request nach Idle (genau der Perplexity-initialize-Fall) bekäme die alte 10-12s-Latenz zurück.
2. **`/health`-Auth-Gate.** Die DO-Liveness-Probe läuft nur noch für Aufrufer mit gültigem Relay-Token (Bearer-Header oder `?token=` für Browser-Diagnose, da Browser keine Header setzen können). Anonyme Aufrufer bekommen den statischen Status `{ status, relay }` ohne DO-Subrequest. Damit ist der neue unauthentifizierte DO-Quota-Brenner zu; das Worker-Request-Kontingent war schon immer anonym verbrennbar und bleibt es (unvermeidbar).
3. **CORS-Scope (H-6).** Neuer Helper `isPluginPath(pathname)` (`/poll`, `/respond`). Der Top-Level-Catch und der HEAD-Handler liefern CORS-Header nur noch für Nicht-Plugin-Pfade; die H-6-Invariante stimmt wieder mit dem Code überein.
4. **Poll-Loop-Generation.** `RelayClient.startPolling()` inkrementiert `pollGeneration` und gibt die Generation an `pollLoop(generation)`. Die Schleife prüft nach jedem await (Poll-Erfolg, Poll-Fehler, Schleifenkopf, Epilog) gegen die aktuelle Generation und beendet sich als stale Loop ohne den geteilten Zustand anzufassen. Damit kann `disconnect()` + `connect()` im Park-Fenster keine Zombie-Schleife mehr hinterlassen.
5. **Supersede-Wire-Test.** Poll A parkt, Poll B verdrängt, POST kommt: A erhält leeren Batch, B erhält den Request, Round-Trip komplett, nichts verloren oder doppelt.
6. **Health-Gate-Assert.** Der Round-Trip-Test failt nach dem Gate-Loop laut (`gateOpen` muss true sein) statt später verwirrend; zusätzlich yieldet der Loop pro Iteration einen Macrotask, damit der asynchrone Token-Digest des Poll-Pfads überhaupt settlen kann (der Grund, warum das Gate vorher nie öffnete).

### Bewusst akzeptiert (dokumentiert, kein Code)

- **Multi-Device-Degradation:** Zwei Obsidian-Instanzen mit demselben Token verdrängen sich am Single-Slot-Waiter gegenseitig. Es gehen keine Requests verloren, aber das verdrängte Gerät fällt auf den 10s-Legacy-Abstand zurück und das parkende Gerät erhält fast alle Requests. Multi-Device am selben Relay ist kein beworbenes Szenario; ein Waiter-Slot pro Gerät stünde in keinem Verhältnis zum Nutzen.

## Akzeptanzkriterien

- AK-01: Anonymes `/health` liefert statischen Status ohne DO-Subrequest; mit Bearer- oder `?token=`-Auth liefert es `plugin.connected` + `plugin.lastPollAgeMs`.
- AK-02: Error-Envelopes und HEAD-Antworten auf `/poll` und `/respond` tragen keine CORS-Header; MCP-Pfade behalten sie.
- AK-03: `connect()` nach `disconnect()` während eines inflight Polls hinterlässt genau eine aktive Poll-Schleife; ein stale Poll-Ergebnis (Erfolg oder Fehler) verändert den Verbindungszustand nicht mehr.
- AK-04: Supersede-Pfad wire-getestet (A leer, B erhält Request, Round-Trip vollständig).
- AK-05: Round-Trip-Test failt am Health-Gate mit klarer Meldung statt später mit 502/Timeout.
- AK-06: DO-Dauer-Arithmetik steht in Code-Kommentar, FIX-23-04-11-Spec und connectors.md.

## Test-Strategie

TDD: Alle Verhaltensänderungen zuerst als failende Tests (RED verifiziert), dann Implementierung (GREEN). Neu: `RelayClient.lifecycle.test.ts` (2 Tests, Zombie-Loop + State-Clobber, mit gemocktem `requestUrl` und Fake-Timern), Wire-Tests für /health-Auth-Gate (3), CORS-Scope (3) und Supersede (1). Doku-Punkte (1) ohne Tests, kein Verhalten geändert.

Ungetestet bleibt weiterhin: reales Cloudflare-Runtime-Verhalten (DO-Verweildauer, Billing, Eviction).

## Out of Scope

- Adaptive Idle-Poll-Absenkung (siehe Fix-Punkt 1, bewusst verworfen).
- Multi-Device-Fairness am Waiter (bewusst akzeptiert, siehe oben).
- License-/Rate-Limit-Schutz des Worker-Request-Kontingents (war schon immer anonym erreichbar).

## Definition of Done

- Worker-Code, RelayClient und Wire-Tests geändert, alle Tests grün, Build grün.
- connectors.md (Health-Token, Free-Plan-Diagnose) und FIX-23-04-11-Spec (Arithmetik-Nachtrag, Supersede-Nachtrag) aktualisiert.
- FIX-Row auf Built.
