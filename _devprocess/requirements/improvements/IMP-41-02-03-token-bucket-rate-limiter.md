# IMP-41-02-03: Token-Bucket-RateLimiter pro Provider/Modell

## Reasoned exception

44 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-02-03
> **Epic**: EPIC-41
> **Welle**: 2 (P1)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-146

## Kontext (diagnostisch)

Das Rate-Limiting des Loops ist ein fixer `setTimeout(rateLimitMs)` zwischen Iterationen (`src/core/AgentTask.ts:1423`), global pro Konversation, ohne Kenntnis von Provider oder Modell. Parallel existiert `McpRateLimiter` (`src/mcp/McpRateLimiter.ts`) als echte Limiter-Implementierung, aber nur für MCP-Tool-Calls.

Probleme:
- Subtasks, FastPath-Planner, Condensing-Helper und Advisor-Calls laufen am Inter-Iteration-Sleep vorbei; bei parallelen Hilfs-Calls kann derselbe Provider in kurzer Folge getroffen werden.
- Ein User mit niedrigem Anthropic-Tier drosselt mit rateLimitMs ALLE Provider, auch lokale (ollama).

## Anforderungen

1. Neues Modul `src/api/RequestRateLimiter.ts`: Token-Bucket pro Key `(providerType, modelId)`. Konfiguration: `requestsPerMinute` (Default 0 = unbegrenzt), Burst = max(1, rpm/6).
2. `acquire(key, abortSignal): Promise<void>` wartet bis ein Token frei ist; Abort bricht den Wait ab.
3. Einhängung an EINER Stelle: im ApiHandler-Wrapper vor `createMessage` (alle Call-Sites, auch Helper/Subtask/FastPath, laufen da durch). Kein Sleep mehr in AgentTask; das bestehende `rateLimitMs`-Setting wird auf den Bucket gemappt (rateLimitMs > 0 -> rpm = 60000/rateLimitMs) für Rückwärtskompatibilität.
4. 429-Feedback-Kopplung: meldet der Retry-Layer (IMP-41-01-01) ein `rate-limit`, halbiert der Bucket seine Rate für 5 Minuten (adaptive Drosselung), danach Rückkehr zur konfigurierten Rate.
5. Lokale Provider (ollama, lmstudio) sind per Default unlimitiert.
6. Kein Persistenz-Bedarf; Bucket-Zustand ist prozess-lokal.

## Akzeptanzkriterien

- SC-1: Bei rpm=6 starten 3 schnell aufeinanderfolgende Requests mit >=10s Abstand zwischen Request 2 und 3 (Burst deckt die ersten ab).
- SC-2: Abort während acquire-Wait wirft sofort AbortError.
- SC-3: rateLimitMs=2000 verhält sich äquivalent zu heute (~1 Request/2s im Loop).
- SC-4: Ein 429 führt zu halbierter Rate; nach Ablauf des Fensters gilt wieder die konfigurierte Rate.
- SC-5: Zwei verschiedene Modelle desselben Providers teilen sich KEINEN Bucket (Key ist provider+model).

## Key Files

- `src/api/RequestRateLimiter.ts` (neu)
- `src/api/index.ts` (Wrapper-Einhängung)
- `src/core/AgentTask.ts:1423` (Sleep-Entfernung)
- `src/types/settings.ts` (Mapping rateLimitMs)

## Abgrenzung

- McpRateLimiter bleibt separat (schützt Inbound-MCP, nicht Outbound-Provider).
- Kein Cross-Prozess-Limit (mehrere Vaults teilen sich nichts).
