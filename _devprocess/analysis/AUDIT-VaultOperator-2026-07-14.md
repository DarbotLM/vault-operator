# Security-Auditbericht

| Feld | Wert |
|------|------|
| Projekt | Vault Operator (`obsidian-agent`) |
| Datum | 2026-07-14 |
| Prüfer | Security-Audit-Skill mit drei Fachprüfungen und einer adversarialen Gegenprüfung |
| Umfang | Vollprüfung: SAST, OWASP Top 10, OWASP LLM Top 10, SCA, Lizenzen, Zero Trust, CI und Release |
| Risikostufe | **High** |
| Sprachen | TypeScript, JavaScript, YAML |
| Vorherige Prüfung | Frühere Prüfung vom 2026-07-14, Fix-Commit `07ed2a12` |
| Geprüfter Stand | Branch `feature/audit-2026-07-14`, Basis `1a1a25e41331`, inklusive des sichtbaren uncommitted `src/api`-Deltas |

## Kurzfassung

| Analysebereich | Critical | High | Medium | Low | Info |
|----------------|----------|------|--------|-----|------|
| SAST | 0 | 0 | 4 | 0 | 0 |
| OWASP Top 10 | 0 | 3 | 0 | 0 | 0 |
| OWASP LLM Top 10 | 0 | 0 | 3 | 1 | 0 |
| Zero Trust | 0 | 0 | 1 | 1 | 0 |
| Codequalität | 0 | 0 | 0 | 1 | 0 |
| SCA | 0 | 0 | 1 | 0 | 4 |
| Lizenzprüfung | 0 | 0 | 0 | 0 | 1 |
| **Gesamt** | **0** | **3** | **9** | **3** | **5** |

Die zentralen Schutzschichten für Tool-Effekte, Pfade, Sandbox-Isolation und MCP-Authentifizierung sind vorhanden. Drei High-Findings umgehen jedoch zugesagte Grenzen: eine vom Client wählbare Quellenidentität, persistierende MCP-Session-Tools trotz ausgeschalteter Schreibfreigabe und veränderliche Abhängigkeiten in privilegierten Release-Jobs. Die Prüfung fand außerdem systemnahe Prompt-Injection-Pfade, Ressourcenlimits, die erst nach der Allokation greifen, und eine aktuelle Build-Abhängigkeit mit CVE.

## Änderung zur früheren Prüfung

| Bereich | Früher | Aktuell |
|---------|--------|---------|
| Config- und Agent-Ordner, `PATH_INPUT_KEYS`, Großschreibung | High, danach behoben | Fixes verifiziert; kein neuer Pfad- oder Geheimniszonen-Bypass gefunden |
| Tool-Ergebnis- und Dokumentgrenzen | Behoben | Bestehende Fixes halten; `attached_file` und Katalogmetadaten sind neue Nachbarpfade |
| ZIP-Extraktion | Behoben | Reale Byte- und Entry-Grenzen vorhanden |
| Abhängigkeiten | Keine erreichbare Runtime-CVE gemeldet | Neue CVE-Datensätze vom Juni und Juli 2026; ein Build-Pfad ist erreichbar |

## P1: sofort beheben

### H-1: Quellenisolation vertraut der Anfrageidentität (CWE-863, A01)

- **Beleg:** `src/core/memory/SourceInterface.ts:55`, `src/mcp/tools/recallMemory.ts:39`, `src/mcp/tools/searchHistory.ts:35` und `src/mcp/tools/getContext.ts:23`. Ein externer Client darf `source_interface` selbst setzen. `get_context` gibt mit `source_interface="obsilo"` persönliche Memory-, Soul-, Skill- und Regelkontexte aus. Sein Schema in `src/mcp/toolDefinitions.ts:35` deklariert dieses Feld nicht; die Dispatcher prüfen keine vollständigen Eingabeschemata.
- **Angriff:** Ein legitimer, kompromittierter oder prompt-injizierter Client mit dem gemeinsamen Bearer-Token gibt sich als andere Oberfläche oder als `obsilo` aus. Bei aktivierter strikter Isolation werden fremde History- und Memory-Partitionen lesbar.
- **Fix:** Identität serverseitig an getrennte Client-Credentials oder Sessions binden, `obsilo` auf externen Transporten sperren, zusätzliche Schemafelder ablehnen und die Regel auf indirekte Reads wie `read_skill` anwenden. Aufwand: L.

### H-2: MCP-Schreibsperre lässt persistierende Session-Tools durch (CWE-862, A01, LLM08)

- **Beleg:** Der Gate in `src/mcp/tools/index.ts:246` sperrt nur Effekt `write`. `sync_session`, `save_conversation` und `close_conversation` tragen in `src/mcp/toolDefinitions.ts:107,203,261` den ungated Effekt `session`. `save_conversation` speichert und indexiert History und startet bei Auto-Sync Memory-Extraktion (`src/mcp/tools/saveConversation.ts:162`). `sync_session` schreibt Memory-Zusammenfassungen, Suchindex und Episoden (`src/mcp/tools/syncSession.ts:104`).
- **Angriff:** Ein Client mit Bearer-Token vergiftet History, Langzeitgedächtnis oder Recipe-Lernen, obwohl `mcpAllowWriteTools=false` gesetzt ist. Die UI verspricht in diesem Zustand externe Lesezugriffe ohne Schreibzugriff.
- **Fix:** Persistierende Session-Tools als `write` klassifizieren oder einen eigenen, standardmäßig ausgeschalteten Session-Write-Consent einführen. Memory-Extraktion und Recipe-Promotion benötigen eine getrennte Freigabe. Aufwand: M.

### H-3: Release-Jobs führen veränderlichen Fremdcode aus (CWE-829, A08, LLM05)

- **Beleg:** `.github/workflows/release.yml:14` besitzt Release-, OIDC- und Attestation-Rechte. Zeilen 28 bis 33 löschen `package-lock.json`, führen `npm install` mit Lifecycle-Skripten aus und installieren `@rollup/rollup-linux-x64-gnu` ohne feste Version. Danach werden Bundle und optionale Assets attestiert und publiziert. `.github/workflows/sync-public.yml:24` baut ebenso vor einem Force-Push. Alle Actions nutzen veränderliche Tags; `softprops/action-gh-release@v2` läuft mit Release-Rechten.
- **Angriff:** Eine kompromittierte, neu aufgelöste Semver-Version oder ein verschobener Action-Tag verändert Release-Dateien. Die Attestation bestätigt anschließend genau diese manipulierten Bytes.
- **Fix:** Den geprüften Lockfile mit `npm ci` verwenden, das Rollup-Paket exakt im Lockfile führen, Lifecycle-Skripte auf eine geprüfte Liste beschränken, Build und Publish in getrennte Jobs legen und Actions auf vollständige Commit-SHAs pinnen. GitHub bezeichnet nur vollständige SHAs als unveränderliche Action-Referenz: [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use). Aufwand: M.

## P2: zeitnah beheben

| ID | Schwere / Kategorie | Beleg und Auswirkung | Maßnahme | Aufwand |
|----|----------------------|----------------------|----------|---------|
| M-1 | Medium, CWE-1427, LLM01/07 | MCP-Beschreibungen aus `McpClient.ts:231` und importierte Skill-Namen und Beschreibungen aus `SkillsManager.ts:184` gelangen ungefiltert in System-Prompt-Abschnitte (`tools.ts:56`, `skillDirectory.ts:16`). Auch nicht aktivierte MCP-Server erscheinen. Ein kompromittierter Server oder importierter Skill erhält so dauerhafte System-Prompt-Platzierung. | Nur aktive Server listen; Metadaten einzeilig kodieren und begrenzen; Herkunft markieren; Langtexte als untrusted Tool-Ergebnis laden; dieselbe Frontmatter-Prüfung für alle Skill-Quellen einsetzen. | M |
| M-2 | Medium, CWE-1427, LLM01/03 | Facts und Session-Ausschnitte werden in `ContextComposer.ts:267` und `MemoryRetriever.ts:82` roh gerendert und über `memory.ts:52` als `PERSISTENT MEMORY` in den System-Prompt gesetzt. Automatisch extrahierte externe Gespräche können instruktionsartige Präferenzen dauerhaft verankern. | Memory als Datenblock mit Herkunft rendern, Grenztags entschärfen, instruktionsartige Facts quarantänisieren und externe Auto-Extraktion vor System-Prompt-Nutzung bestätigen lassen. | M |
| M-3 | Medium, CWE-1427, LLM01 | Textanhänge werden in `AttachmentHandler.ts:215,281` als `<attached_file>` ohne `defangBoundaryTags` eingefügt. `attached_file` fehlt in `BaseTool.ts:148` und `securityBoundary.ts:28`. Eine Datei kann den Wrapper schließen und Folgeinhalt als Nutzeranweisung darstellen. | Alle Anhänge über denselben untrusted Formatter führen, `attached_file` registrieren und Regressionstests für schließende Tags ergänzen. | S |
| M-4 | Medium, CWE-532, A09, LLM06 | `ToolExecutionPipeline.ts:841` übergibt komplette Ergebnisse an `OperationLogger`. `OperationLogger.ts:220` kürzt nur auf 2.000 Zeichen; Parameter werden redigiert, Resultate nicht. Der Beginn gelesener Notizen, Web- oder MCP-Inhalte landet bis zu 30 Tage im Klartextlog und kann synchronisiert oder exportiert werden. | Pro Tool nur Pfad, Länge, Hash, Status und sichere Zusammenfassung loggen; Resultate vor Persistenz credential-redigieren; Dokumentation und Tests anpassen. | M |
| M-5 | Medium, CWE-284/400, LLM07/08 | `IframeSandboxExecutor.ts:108` entfernt bei Erfolg oder Timeout nur Tracking. Der iframe bleibt aktiv; spätere Bridge-Nachrichten werden in Zeile 272 ohne aktive Execution-ID akzeptiert. Verzögerter Code darf weiter lesen, schreiben oder Netzaufrufe senden; Writes verlieren Checkpoint-Zuordnung. `vaultMkdir` umgeht zudem Write-Rate und Snapshot. | Frame oder killbaren Worker nach Abschluss und Timeout beenden; jede Bridge-Anfrage an eine aktive, kurzlebige Capability binden; `mkdir` wie andere Writes zählen und snapshotten. | M |
| M-6 | Medium, CWE-1333, A04, LLM04 | `safeRegex.ts:23,35` erkennt begrenzte äußere Wiederholungen nicht. `(a|aa){1,32}$` wurde akzeptiert und blockierte V8 bei 34 Zeichen für rund 1,3 Sekunden. `SearchFilesTool.ts:63` führt solche Muster synchron über bis zu 500 Dateien aus; `read` läuft ohne Freigabekarte. | RE2 oder Literalmodus für nicht vertrauenswürdige Muster verwenden; volle JavaScript-RegEx nur in einem terminierbaren Worker mit harter Deadline. | M |
| M-7 | Medium, CWE-400, A04, LLM04 | `WebFetchTool.ts:438` sammelt beliebig viele Chunks und setzt die 2-MB-Grenze erst nach `Buffer.concat` (`:224`). Der Socket-Timeout misst Inaktivität. `SandboxBridge.ts:303` hat denselben Allokationspfad für erlaubte CDNs. Langsame oder große Antworten können den Obsidian-Renderer beenden. | Bytes im `data`-Handler zählen, `Content-Length` früh prüfen, Verbindung am Cap zerstören und eine absolute Laufzeitgrenze setzen. | S |
| M-8 | Medium, CWE-494/829, LLM05 | `EsbuildWasmManager.ts:401` löst modellgewählte npm-Pakete über `latest` auf. `verifyPackageIntegrity` vertraut den ersten Download und ersetzt den Hash automatisch bei Versionswechsel (`:429`). Ein kompromittierter Maintainer, Registry- oder CDN-Pfad wird beim ersten Einsatz akzeptiert und im Sandbox-Code ausgeführt. | Exakte Versionen und vollständigen Dependency-Graph mit vorab bekannten Hashes verlangen; bei Registry-Fehler abbrechen; Cache bei jedem Load prüfen; Version und Hash in der Freigabe zeigen. | L |
| M-9 | Medium, CWE-400, A06 | `adm-zip@0.5.17` in `package-lock.json` ist von [CVE-2026-39244](https://www.cve.org/CVERecord?id=CVE-2026-39244) betroffen. `onnxruntime-node@1.24.3` nutzt es im Postinstall-Downloader. Der fehlerhafte Code ist nicht im Plugin-Bundle, kann aber Release- und Install-Builds durch eine präparierte ZIP-Datei beenden. | Lockfile auf `adm-zip@0.5.18` aktualisieren, Postinstall im Release vermeiden oder isolieren und den Build mit dem aktualisierten Lockfile wiederholen. | S |

## P3: beobachten und bereinigen

| ID | Stufe | Befund | Maßnahme |
|----|-------|--------|----------|
| L-1 | Low, CWE-918, A10 | Provider- und MCP-Guards prüfen Hostnamen, aber keine aufgelösten Adressen (`providerUrlGuard.ts:90`, `obsidianFetch.ts:86`). DNS-Rebinding benötigt einen vom Nutzer konfigurierten Angreiferhost; TLS verhindert den üblichen Zugriff auf beliebige interne HTTPS-Dienste. | A- und AAAA-Adressen vor Connect prüfen, nur öffentliche Ziele zulassen und die geprüfte Adresse für den Socket pinnen. |
| L-2 | Low, LLM04/08 | Der Standard setzt Rate-Limit und Kostenwarnung auf null; ein taskweiter Token- oder Kostenstopp über Root, Subtasks, Advisor, Memory und Condensation fehlt. Iterations- und Tiefenlimits begrenzen den Schaden. | Gemeinsames Run- und Tagesbudget reservieren, abrechnen und bei Erschöpfung den Taskbaum stoppen. |
| L-3 | Low, A08 | `relay/package.json` hat keinen Lockfile und keine eigene Dependabot-Abdeckung. Der In-App-Deployer nutzt eingebetteten Worker-Code und ist nicht betroffen; der manuelle Wrangler-Pfad ist nicht reproduzierbar geprüft. | `relay/package-lock.json` committen, `npm ci` dokumentieren und Dependabot für `/relay` ergänzen. |

## SCA und Lizenzen

Der offizielle npm-Audit meldete für Vollbaum und Production-Baum jeweils 0 Findings. OSV meldete für 906 eindeutige gesperrte Paket-Versionen ebenfalls 0. Die am 8. und 10. Juli 2026 publizierten CVE-Datensätze zeigen, dass diese Feeds zeitweise hinterherlaufen. Alle 935 Lockfile-Einträge besitzen Integrity-Hashes und stammen von `registry.npmjs.org`.

| Paket | Advisory | Kontext | Status |
|-------|----------|---------|--------|
| `adm-zip@0.5.17` | CVE-2026-39244 | Postinstall von `onnxruntime-node` | Medium, auf 0.5.18 aktualisieren |
| `brace-expansion@5.0.6` | CVE-2026-13149 | ExcelJS-Node-Pfad, nicht im Browser-Bundle | Info, auf 5.0.7 aktualisieren |
| `protobufjs@8.6.5` | CVE-2026-59877 | ONNX nutzt `minimal`; betroffener `.proto`-Parser nicht erreichbar | Info, auf 8.6.6 oder höher aktualisieren |
| `image-size@2.0.2` | CVE-2025-71329, CVE-2025-71330 | Durch Browser-Mapping ausgeschlossen, keine Fix-Version publiziert | Info, Node-Nutzung weiter sperren |
| `js-yaml@5.1.0` | CVE-2026-59868, CVE-2026-59870 | Nur Entwicklung über ESLint | Info, auf 5.2.1 aktualisieren |

Die Lizenzinventur fand überwiegend MIT, Apache-2.0, ISC und BSD. `jszip` kann unter MIT, DOMPurify unter Apache-2.0 verwendet werden. `buffers@0.1.1` besitzt weder Lizenzfeld noch Lizenzdatei. Der Pfad `exceljs → unzipper → binary → buffers` ist im Installationsbaum vorhanden, laut Esbuild-Metafile jedoch nicht im ausgelieferten Office-Bundle. Status: **Info / Review**, vor einer künftigen Node-Distribution Lizenz klären oder Abhängigkeit ersetzen.

## Positive Befunde

- Die zentrale Effekt-Registry ist fail-closed; Config- und Self-Modify-Effekte verlangen immer eine Karte.
- Vault-, Config- und Agent-Pfade werden über Pipeline, MCP und Sandbox getrennt geprüft. Die Gegenprüfung fand keinen aktuellen Escape in diesen Sinks.
- Der aktive Sandbox-Backend ist ein iframe mit opaque Origin, `allow-scripts`, CSP und einer schmalen Host-Bridge. Das begrenzt M-5 und M-8 auf Bridge-Rechte statt Host-RCE.
- `web_fetch` prüft Redirect-Ziele pro Hop und vergleicht nach Connect die tatsächliche Remote-Adresse. Dieser Schutz fehlt nur in den unter L-1 genannten Provider- und MCP-Transporten.
- SafeStorage warnt sichtbar vor Klartext-Fallback; optionale Release-Assets werden mit eingebetteten SHA-256-Werten geprüft.
- SQL-Pfade verwenden Parameter, UI-Fragmente werden mit DOMPurify bereinigt, und die Secret-Suche fand nur Test- oder Dokumentationswerte.

## Abdeckung

| Standard | Ergebnis |
|----------|----------|
| OWASP A01 bis A10 | A01: H-1/H-2. A02, A03, A05 und A07 ohne neues Finding. A04: M-5 bis M-7 und L-2. A06: M-9 und Info-SCA. A08: H-3/M-8/L-3. A09: M-4. A10: L-1. |
| OWASP LLM01 bis LLM10 | LLM01: M-1 bis M-3. LLM02 und LLM09 ohne neues Finding. LLM03: M-2. LLM04: M-6/M-7/L-2. LLM05: H-3/M-8/M-9. LLM06: M-4. LLM07: M-1/M-5. LLM08: H-2/M-5/L-2. LLM10 ist für das lokale Modell-Hosting nicht anwendbar. |
| Zero Trust | Identität nicht aus Clientdaten ableiten, kurzlebige Sandbox-Capabilities, Artefakte vor Ausführung prüfen und Netzwerkziel nach DNS-Auflösung prüfen. Findings H-1, M-5, M-8 und L-1. |

## Verifikation und Grenzen

- Bestehende Suite: **452 Testdateien, 4.730 bestanden, 1 erwarteter Fehlschlag**. TypeScript-Prüfung mit `noEmit` und `skipLibCheck`: bestanden.
- ReDoS-Probe: `(a|aa){1,32}$` gegen 34 Zeichen, rund 1,3 Sekunden in Node/V8.
- Ergänzende Verfahren: manuelle Datenflussanalyse, CWE-Muster, Lockfile- und Lizenzinventur, npm-Audit, OSV-Abgleich, CVE.org, Bundle-Metafile und das vorhandene CodeQL-SARIF.
- `codeql-results.sarif` stammt vom 2026-06-25. Die 32 Treffer wurden als Zusatzsignal geprüft; CodeQL selbst wurde nicht neu ausgeführt.
- Analysiert: 1.058 getrackte TypeScript-Dateien mit rund 212.700 Zeilen, Workflows, Buildskripte, `relay/`, Abhängigkeiten und erzeugte Bundles für Reachability.
- Ausgeschlossen: `forked-kilocode/`, externe Penetrationstests, Cloud-Kontokonfiguration, Zertifizierung und Rechtsberatung. `node_modules/` wurde nur für SCA, Lizenzen, Lifecycle-Skripte und Bundle-Reachability gelesen.
- Der Build wurde nicht gestartet, da während der Prüfung fremde Änderungen an `main.js` und `src/api/*` erschienen. Diese Änderungen blieben unangetastet; Tests und TypeScript-Prüfung liefen gegen den sichtbaren Workspace.
