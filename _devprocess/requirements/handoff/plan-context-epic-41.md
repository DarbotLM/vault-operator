# plan-context: EPIC-41 Agent Loop & Harness Hardening

> Kontext-Brücke Architecture -> Coding.
> **Erstellt**: 2026-07-02
> **Branch**: feature/epic-41-agent-loop-hardening
> **Quelle**: Agent-Loop-Vollanalyse 2026-07-02 (5 Explore-Agents), EPIC-41, ADR-145..151

## 1. Auftrag

Drei Wellen über den Agent-Loop und Harness: W1 Robustheit-Quick-Wins (P0), W2 Strukturumbau (P1), W3 Zukunftsfähigkeit (P2). 16 Items, alle als IMP-41-WW-NN-Specs unter `_devprocess/requirements/improvements/`.

## 2. Tech-Stack-Anker (verifiziert am Code-Stand 2026-07-02)

| Konzept | Entry-Point | Anker |
|---|---|---|
| Haupt-Loop | `src/core/AgentTask.ts` | run() ab :464, innerer for-Loop :1387, Stream :1547 |
| Retry/Overflow-Regex | `src/core/AgentTask.ts` | :2157 (overflow), :2188 (429) |
| Tool-Batch | `src/core/AgentTask.ts` | PARALLEL_SAFE :938, Promise.all :1841, sequenziell :1868 |
| Pipeline | `src/core/tool-execution/ToolExecutionPipeline.ts` | executeTool :440, Gates :463-489, Approval :855 |
| Approval-UI | `src/ui/AgentSidebarView.ts` | showApprovalCard :4780 |
| System-Prompt | `src/core/systemPrompt.ts` | buildSystemPromptForMode :159, Marker :69, Diagnose :324 |
| Token-Schätzung | `src/core/AgentTask.ts` :2311, `src/types/model-registry.ts` :502 | char/4 |
| Anthropic-Provider | `src/api/providers/anthropic.ts` | Thinking-Strip :126-129, Stream :269-356 |
| Cache-Capability | `src/api/capabilities.ts` | CACHE_CAPABILITY_TABLE (Muster für ADR-147) |
| Rate-Limit-Sleep | `src/core/AgentTask.ts` :1423 | setTimeout |
| FastPath | `src/core/FastPathExecutor.ts`, Trigger `AgentTask.ts:773-883` | source='fastpath' Bypass ToolExecutionPipeline.ts:463 |
| Runner | `src/core/agent/AgentTaskRunner.ts` | ADR-138-Wrapper, Options-Objekt |
| ConversationStore | `src/core/history/ConversationStore.ts` | save :262, LazyConversationId |
| GlobalFS-Root | Storage-Layout memory | price-catalog.json-Muster für inflight/ |

## 3. Wellen-Reihenfolge und Abhängigkeiten

```
W1 (unabhängig voneinander, in dieser Reihenfolge):
  IMP-41-01-01 Retry-Layer          -> Fundament für W2/W3-Resilienz
  IMP-41-01-03 Tail-Caps            -> klein, isoliert
  IMP-41-01-04 TokenEstimator       -> speist Condensing-Trigger
  IMP-41-01-02 Approval-Timeout     -> UI + Pipeline
  IMP-41-01-05 Signed-Thinking      -> Provider-only

W2 (Reihenfolge bindend):
  IMP-41-02-04 Capabilities-Registry   (kein Vorläufer)
  IMP-41-02-03 RateLimiter             (nutzt Retry-Klassifikation aus 01-01)
  IMP-41-02-05 FastPath-Trust          (kein Vorläufer)
  IMP-41-02-02 Batch-Splitter          (VOR Engine-Extraktion, damit die Engine ihn erbt)
  IMP-41-02-01 LoopEngine + State      (der große Umbau, zuletzt in W2)

W3 (nach W2):
  IMP-41-03-04 MessageLog           (braucht Engine)
  IMP-41-03-01 Task-Resume          (braucht LoopState + MessageLog)
  IMP-41-03-02 Circuit-Breaker      (braucht Retry-Klassifikation)
  IMP-41-03-03 Wire-Adapter         (braucht Capabilities)
  IMP-41-03-06 Hierarchisches Condensing (unabhängig, jederzeit nach W1)
  IMP-41-03-05 Multi-Task           (braucht Engine + RateLimiter, LETZTES Item)
```

## 4. Bindende Constraints

- **TDD:** failing test vor jedem Production-Code (globale Regel).
- **Verhaltens-Parität W1+W2:** außer besserer Fehlertoleranz kein User-sichtbares Delta (ASR-41-06). Bestehende Suite (~3693 Tests) bleibt nach JEDEM Schritt grün; die 11 pre-existing Bedrock-Failures sind bekannt und zählen nicht.
- **Review-Bot-Regeln:** kein console.log, kein fetch (requestUrl/SDK), keine floating promises, registerInterval für Timer in UI-Komponenten.
- **Bundle-Budget:** kein Tokenizer-Bundle, keine neuen Dependencies ohne Not (ADR-146/148 Alternativen-Entscheid).
- **Settings-Kompatibilität:** rateLimitMs wird gemappt, nie entfernt; neue Settings mit Defaults, die Alt-Verhalten erhalten (approvalTimeoutMinutes-Default aktiv ist die EINE bewusste Verhaltensänderung, im Release-Note zu nennen).
- **Build+Deploy nach jedem Implementierungsschritt** (npm run build).

## 5. Nicht betroffen (Blast-Radius-Grenze)

- ToolRegistry, TOOL_GROUPS, Modes (nur FastPath-Trust berührt Gate-Logik)
- Memory v2, Mastery, Stigmergy-Daemon (Interceptor-Migration verschiebt nur Code)
- MCP-Layer, McpRateLimiter
- ConversationStore-Dateiformat, Checkpoints (Shadow-Git)
- ModelPricing, PriceCatalogService
- EPIC-40-Items (FIX-PERF-*)

## 6. Dialog

### Fragen an /coding (2026-07-02, offen)

- D-01: Beim LoopEngine-Umbau (IMP-41-02-01): falls sich zeigt, dass einzelne Interceptors zirkulär vom Engine-Internals abhängen (z.B. FastPath braucht Prompt-Cache-Zugriff), ist ein zweistufiger Hook-Kontrakt (pre/post) erlaubt; ADR-145 dann amendieren statt brechen.
- D-02: Sollte der count_tokens-Endpoint im Anthropic-SDK der gebundelten Version fehlen, Fallback auf direkten requestUrl-Call gegen /v1/messages/count_tokens; SDK-Version NICHT bumpen ohne separate Entscheidung.
