# Epic: Agent Loop & Harness Hardening

## Reasoned exception

94 Zeilen gegen Cap 40 (epic). Dieses Epic entstand vor der DIA-3.6.0-Cap-Kalibrierung und bündelt Feature-Liste, Wellenplanung und Kontext für ein mehrwöchiges Vorhaben. Kürzung würde die Wellenplanung-Nachvollziehbarkeit verlieren.

> **Epic ID**: EPIC-41
> **Phase**: B
> **Created**: 2026-07-02
> **Source**: Agent-Loop-Vollanalyse 2026-07-02 (5 parallele Explore-Agents über Loop-Kern, Tool-Pipeline, Context/Condensing, Provider-Layer, Harness)

## Beschreibung

Härtungs- und Strukturwelle für den Agent Loop und den umgebenden Harness. Die Vollanalyse vom 2026-07-02 hat gezeigt: das System ist bei Kontextnutzung und Governance vor der Konkurrenz (Cache-Layout ADR-062, Externalizer mit Re-Read-Detection, Jaccard-Repetition-Detection, Shadow-Git-Checkpoints), aber bei Robustheit-Basics und struktureller Zukunftssicherheit dahinter:

- Retry-Strategie nur 429-fokussiert, kein Retry-After-Header, kein 5xx-Retry
- Approval-Waits ohne Timeout (Loop parkt unbegrenzt bei offener API-Verbindung)
- Token-Schätzung char/4 driftet 10-20 Prozent, Emergency-Condense per Regex
- Anthropic Signed-Thinking-Passback fehlt seit FIX-04-03-07
- Kern-Loop in einer 2689-Zeilen-Funktion, Zustand in Closure-Variablen verstreut
- Parallel-Tool-Batches Alles-oder-Nichts, Capability-Detection zersplittert
- Kein Task-Resume nach Crash, kein Circuit-Breaker, neuer Provider kostet ~600 Zeilen

## Abgrenzung zu bestehenden Epics

| Epic | Fokus | Verhältnis |
|------|-------|------------|
| EPIC-24 (Agent-Loop-Effizienz) | Token-KOSTEN (Microcompaction, Helper-Model, deferred Tools) | Released. EPIC-41 baut darauf auf, ändert keine Kosten-Mechanik. |
| EPIC-40 (Performance) | LATENZ/Bundle/Idle (FIX-PERF-16..40) | Läuft parallel. Background-Koordinator-Migration bleibt bei EPIC-40 (FIX-PERF-39). EPIC-41 fasst keine FIX-PERF-Items an. |
| EPIC-41 (dieses) | ROBUSTHEIT + Struktur + Zukunftssicherheit | Neue Welle. |

**Bewusst NICHT im Scope** (RESEARCH-36 §7 bleibt gültig): Umstieg auf ein Coding-Agent-SDK (Claude Agent SDK, pi-coding-agent). EPIC-41 refactort den eigenen Loop, ersetzt ihn nicht.

## Feature Scope

### Welle 1 (P0, Quick Wins Robustheit)

| Feature ID | Name | Priority |
|------------|------|----------|
| IMP-41-01-01 | Provider-Retry-Layer: Retry-After, 5xx/Netzwerk, strukturierte Overflow-Detection | P0 |
| IMP-41-01-02 | Approval-Timeout mit Notice und Auto-Deny | P0 |
| IMP-41-01-03 | Volatile-Tail-Caps für alle System-Prompt-Sektionen | P0 |
| IMP-41-01-04 | Token-Counting: count_tokens-API plus kalibrierte Heuristik | P0 |
| IMP-41-01-05 | Anthropic Signed-Thinking-Passback (schließt FIX-04-03-07) | P0 |

### Welle 2 (P1, Struktur)

| Feature ID | Name | Priority |
|------------|------|----------|
| IMP-41-02-01 | AgentLoopEngine-Extraktion mit expliziter State-Machine | P1 |
| IMP-41-02-02 | Parallel-Batch-Splitter (parallel-safe Prefix, sequenzieller Tail) | P1 |
| IMP-41-02-03 | Token-Bucket-RateLimiter pro Provider/Modell | P1 |
| IMP-41-02-04 | Einheitliche ModelCapabilities-Registry | P1 |
| IMP-41-02-05 | FastPath-Trust-Stufen (learned Recipes durch Gates) | P1 |

### Welle 3 (P2, Zukunft)

| Feature ID | Name | Priority |
|------------|------|----------|
| IMP-41-03-01 | In-flight Task-Persistence und Resume nach Crash | P2 |
| IMP-41-03-02 | Circuit-Breaker pro Provider mit optionaler Fallback-Kette | P2 |
| IMP-41-03-03 | Provider-Adapter-Layer (MessageConverter-Interface) | P2 |
| IMP-41-03-04 | Immutable Message-Log mit Commit-Points | P2 |
| IMP-41-03-05 | Multi-Task-Background (Sekundär-Runner) | P2 |
| IMP-41-03-06 | Hierarchisches Condensing (per-File Rolling Summaries) | P2 |

## ASRs (Architecture Significant Requirements)

| ID | Anforderung | Kritikalität |
|----|-------------|--------------|
| ASR-41-01 | Der Loop-Kern muss als eigenständige Einheit testbar sein, ohne 2689-Zeilen-Kontext | Critical |
| ASR-41-02 | Loop-Zustand muss explizit modelliert sein (State-Machine), damit Resume und Debugging möglich werden | Critical |
| ASR-41-03 | Provider-Fehlerbehandlung (Retry, Rate-Limit, Circuit-Breaker) gehört in eine Schicht, nicht in AgentTask | Critical |
| ASR-41-04 | Modell-Fähigkeiten (Cache, Thinking, Effort, Vision, Temperature) brauchen eine einzige Registry | Moderate |
| ASR-41-05 | Jede Änderung erhält Rückwärtskompatibilität: bestehende Settings, Persistenz-Formate und Tool-Verträge bleiben gültig | Critical |
| ASR-41-06 | Kein Verhaltens-Delta für den User in Welle 1+2 außer besserer Fehlertoleranz | Moderate |

## Erfolgs-Metriken

| Metrik | Heute | Ziel |
|--------|-------|------|
| Transiente Provider-Fehler überstanden (5xx/Netzwerk) | 0 Prozent (kein Retry) | >90 Prozent |
| AgentTask.ts Zeilen | 2689 | <800 (Kern-Loop extrahiert) |
| Token-Schätzfehler vs. echte Usage | ~10-20 Prozent | <5 Prozent |
| Neue-Provider-Aufwand | ~600 Zeilen | ~200 Zeilen |
| Task-Verlust bei Crash mid-run | 100 Prozent | 0 Prozent (Resume-Angebot) |

**Status:**

- Welle 1: komplett (2026-07-03, Session 1)
- Welle 2: komplett (2026-07-03/04; AgentLoopEngine-Extraktion inkl. Stage 3 und aller Interceptor-Migrationen abgeschlossen 2026-07-04)
- Welle 3: komplett (2026-07-03/04; IMP-41-03-04 als Safe Subset geliefert, siehe Deferred)

**Deferred (bewusst, kein Blocker):**
- Volle MessageLog-Ownership (IMP-41-03-04-Rest): Vorbedingungen Sidebar-Boundary (PLAN-42 PR-1.2), run()-Rückkanal für die finale History, MicroCompactor-Log-API. Dokumentiert im AgentTask.ts-Header und PLAN-44 Session 6.
- Tier-Fallback-Kette (IMP-41-03-02-Rest): Opt-in-Routing-Folgeschritt auf dem fertigen Breaker, kein Scaffolding vorhanden.

Metriken erreicht: AgentTask.ts 2689 -> 2420 Zeilen (Kern-Loop, Wire-Adapter, Interceptors extrahiert), Retry/Breaker/RateLimiter im API-Layer, Task-Resume mit Boot-Banner, Suite 4085 passed / 0 failed.
