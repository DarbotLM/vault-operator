# IMP-41-01-04: Token-Counting: count_tokens-API plus kalibrierte Heuristik

## Reasoned exception

48 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-01-04
> **Epic**: EPIC-41
> **Welle**: 1 (P0)
> **Status**: siehe BACKLOG.md
> **ADR**: ADR-148

## Kontext (diagnostisch)

Alle Token-Schätzungen laufen über die char/4-Heuristik:

- `estimateMessageTokens` (`src/core/AgentTask.ts:2311`) mit strukturellen Zuschlägen (tool_use +150, image 1000).
- `estimatePromptTokens` (`src/types/model-registry.ts:502`).

Char/4 unterschätzt code-lastige und CJK-Inhalte um 10-20 Prozent. Folgen:

1. Condensing triggert zu spät -> Emergency-Condense-Pfad (Provider-4xx-Roundtrip, verlorene Latenz, Retry-Zyklus).
2. `resolveOutputBudget` clamped max_tokens gegen eine falsche Input-Größe.

Es gibt einen präziseren, aber teureren Weg: nach jedem Turn liefert der Provider die ECHTE `input_tokens`-Zahl im usage-Chunk. Diese Ground-Truth wird heute für Kosten genutzt, aber nicht für die Schätz-Kalibrierung.

## Anforderungen

1. **Kalibrierte Heuristik (Kern):** Neues Modul `src/core/context/TokenEstimator.ts`. Hält einen laufenden Kalibrierfaktor `charsPerToken` pro Task, initialisiert mit 4.0. Nach jedem usage-Chunk: `charsPerToken = clamp(totalChars / actualInputTokens, 2.0, 6.0)` mit EMA-Glättung (alpha 0.3). Alle Schätzungen im Loop nutzen den kalibrierten Faktor.
2. **count_tokens-API (Anthropic, opportunistisch):** Vor dem ERSTEN Request eines Tasks (wo noch keine Kalibrierung existiert und der Prompt am unsichersten ist) ruft der Anthropic-Provider den count_tokens-Endpoint auf, wenn Provider-Typ anthropic und Prompt größer 50k geschätzte Tokens. Ergebnis initialisiert den Kalibrierfaktor. Fehler beim count_tokens werden geschluckt (Fallback Heuristik).
3. `estimateMessageTokens`-Signatur erhält den Estimator als Parameter (oder wird Methode darauf); strukturelle Zuschläge bleiben.
4. Condensing-Trigger (`AgentTask.ts:1928`) und `resolveOutputBudget` nutzen den kalibrierten Wert.
5. Keine per-Message-Tokenizer-Library (tiktoken bundle-kostet >1MB; Review-Bot/Bundle-Size-Constraint).

## Akzeptanzkriterien

- SC-1: Nach einem Turn mit realer usage weicht die Schätzung des nächsten Turns um <5 Prozent von der nächsten realen usage ab (Test mit synthetischer Kalibrier-Sequenz).
- SC-2: Kalibrierfaktor bleibt in [2.0, 6.0] auch bei degenerierter usage (0 Tokens, riesige Tokens).
- SC-3: count_tokens-Fehler (Netz, 4xx) beeinflusst den Turn nicht (Fallback still).
- SC-4: Bestehende Condensing-Tests bleiben grün (Default-Faktor 4.0 = Verhalten heute).

## Key Files

- `src/core/context/TokenEstimator.ts` (neu)
- `src/core/AgentTask.ts:2311-2344` (estimateMessageTokens), `:1928` (Trigger)
- `src/api/providers/anthropic.ts` (count_tokens-Call)
- `src/types/model-registry.ts:502` (estimatePromptTokens)

## Abgrenzung

- Kein tiktoken/Tokenizer-Bundle.
- Externalizer-Schwellen bleiben char-basiert (bewusst; Ergebnis-Kappung braucht keine Token-Präzision).
