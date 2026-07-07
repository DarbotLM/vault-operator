# ADR-148: Deploy-freie Modell-Metadaten (Generations-Inferenz + Learned Output-Caps)

> **Status**: Accepted
> **Datum**: 2026-07-05
> **Items**: FEAT-45-01 (Welle 1), FEAT-45-02 (Welle 2, geplant)
> **Bezug**: ADR-146 (Retry-Layer, wird um output-cap erweitert), ADR-147 (Capabilities-Registry, Welle 2 verdrahtet sie), FIX-04-03-12/-14, BUG-2

## Kontext

Drei Vorfälle derselben Klasse innerhalb weniger Wochen: Ein neues Modell erschien, die statische `MODEL_REGISTRY` kannte es nicht, und ein Consumer lief in eine stille Falle (BUG-2: Opus 4.7/4.8/Fable auf 8192-Output-Budget; FIX-04-03-12: temperature-400 bei Claude 5; FIX-04-03-14: Sonnet 5 auf 8192, Daily-Briefing-Läufe rissen zweimal im Reasoning ab). Jeder Vorfall erforderte einen Code-Deploy. Die Fähigkeits-Dimensionen (temperature, Thinking-Form, effort) sind seit FIX-04-03-12 generations-pattern-basiert und damit robust; die Größen-Dimensionen (maxTokens, contextWindow) blieben Exact-Key-Lookups mit dem Legacy-Default 8192 für alles Unbekannte. Betroffen waren zum Analysezeitpunkt außer neuen Claude-Releases auch das gesamte aktuelle OpenAI-Lineup und Gateway-IDs.

## Entscheidung

Defense in Depth in drei Schichten; die Registry wird von der Pflicht zur Optimierung:

1. **Generations-Inferenz (Schicht 1)**: `getModelInfo` fällt bei Registry-Miss auf `inferModelInfo` zurück: dokumentierte FAMILIEN-UNTERGRENZEN per Regex (Opus 4.7+/5+, Sonnet 5+, Fable/Mythos: 1M/128k; Haiku 5+ und unbekannte 4.x: 200k/64k; sonstige Claude: 200k/32k). Keine erfundenen Zahlen für Nicht-Claude-Familien. Der Auto-Default für komplett Unbekannte steigt von 8192 auf 16384: eine zu hohe Schätzung wird jetzt von Schicht 3 korrigiert, eine zu niedrige trunkiert still (der teurere Fehlermodus).
2. **Remote-Kataloge (Schicht 2, Welle 2)**: PriceCatalogService-Erweiterung um context_length/max_completion_tokens aus der ohnehin geladenen OpenRouter-Antwort; Lookup-Kette exact -> live-catalog -> discoveredModels -> Inferenz in der ADR-147-Registry.
3. **Learned Output-Caps (Schicht 3)**: Neue Fehlerklasse `output-cap` im Retry-Layer (inkl. Smithy-Shape-Erkennung: Bedrock-Fehler tragen name/$metadata statt status und klassifizierten bisher als unknown). Der Loop macht EINEN Korrektur-Retry pro Task: Limit aus der Anthropic-Fehlermeldung parsen (`max_tokens: X > Y`) oder als Fallback halbieren, in `learned-model-caps.json` (GlobalFS) persistieren, per Modul-Setter in `resolveOutputBudget` als zusätzlichen Ceiling-Clamp injizieren (Muster: setLivePriceCatalog). Caps können nur sinken.

## Alternativen

- **A: Registry weiter pflegen.** Contra: Deploy-Zwang pro Modell-Release, dreifach bewiesene Ausfallklasse. Verworfen.
- **B: Nur Remote-Katalog.** Pro: exakte Werte. Contra: offline kaputt, Bedrock-only-IDs teils nicht gelistet, Katalog-Lag bei Release-Tagen. Als Schicht 2 übernommen, nicht als Alleinlösung.
- **C: Nur optimistisch senden und 400 behandeln.** Contra: ohne Inferenz zahlt jeder erste Lauf einen Fehl-Roundtrip; ohne Parser lernt man nichts. Als Schicht 3 übernommen, kombiniert mit 1.
- **D (gewählt): 1+3 sofort, 2 als Folge.**

## Konsequenzen

- Ein neues Claude-Modell funktioniert ab Tag 1 mit 32k-Budget; ein völlig fremdes Modell lernt sein echtes Limit nach höchstens einem korrigierten Request und behält es über Neustarts.
- Exakte Registry-Einträge behalten Vorrang (keine Verhaltensänderung für registrierte Modelle); die Pflege-Regel wird zur Optimierung (Feintuning, displayName).
- Bedrock-Fehler klassifizieren generell korrekt (Smithy-Shape), nicht mehr als unknown -> fail.
- Bewusste Verhaltensänderung: Unknown-Default 16384 statt 8192 (im Test dokumentiert).
- Risiko: Fehltext-Formate ändern sich. Gegenmaßnahme: Klassifikation verlangt max_tokens-Bezug UND schließt budget_tokens/prompt-too-long explizit aus; der Korrektur-Retry ist one-shot pro Task.
