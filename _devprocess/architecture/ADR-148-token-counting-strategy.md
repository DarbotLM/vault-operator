# ADR-148: Token-Counting-Strategie (kalibrierte Heuristik plus count_tokens)

> **Status**: Proposed
> **Datum**: 2026-07-02
> **Epic**: EPIC-41
> **Items**: IMP-41-01-04
> **Bezug**: FIX-18-04-02 (Output-Budget-Clamping), FIX-COMPACT-Welle (Condensing-Trigger)

## Kontext

Alle Token-Schätzungen laufen über die char/4-Heuristik (estimateMessageTokens, estimatePromptTokens). Sie unterschätzt Code/CJK um 10-20 Prozent; das verzögert Condensing bis in den Emergency-4xx-Pfad und verfälscht das Output-Budget-Clamping. Ein Tokenizer-Bundle (tiktoken >1MB WASM) verbietet sich wegen Bundle-Size (main.js-Budget, Review-Bot).

## Entscheidung

Zweigleisig, ohne Tokenizer-Bundle:

1. **Laufende Kalibrierung**: `TokenEstimator` hält einen per-Task-Faktor charsPerToken (Start 4.0, EMA alpha 0.3, geclamped [2.0, 6.0]), gespeist aus den ECHTEN input_tokens jedes usage-Chunks. Alle Loop-Schätzungen (Condensing-Trigger, Output-Budget) nutzen den kalibrierten Faktor.
2. **count_tokens-API opportunistisch**: nur vor dem ersten Request eines Tasks, nur Anthropic, nur bei großen Prompts (>50k geschätzt); initialisiert den Faktor. Fehler fallen still auf die Heuristik zurück.

## Alternativen

- **A: tiktoken/claude-tokenizer bundlen.** Pro: präzise offline. Contra: >1MB Bundle-Zuwachs, nur je ein Vokabular korrekt, Review-Bot-Risiko. Verworfen.
- **B: count_tokens vor JEDEM Request.** Pro: exakt. Contra: +1 API-Roundtrip Latenz pro Iteration, nur Anthropic. Verworfen.
- **C: Status quo char/4.** Contra: systematischer Bias, Emergency-Pfad als Normalfall bei Code-Tasks. Verworfen.
- **D (gewählt): Ground-Truth-Kalibrierung aus usage plus einmaliger count_tokens-Seed.** Pro: konvergiert nach einem Turn auf <5 Prozent Fehler, null Bundle-Kosten, provider-agnostisch (usage liefern alle). Contra: erster Turn eines Tasks bleibt heuristisch (durch Seed gemildert).

## Konsequenzen

- Condensing triggert früher und präziser; der Emergency-Pfad wird zur echten Ausnahme.
- resolveOutputBudget clamped gegen realistischere Input-Größen.
- Der Estimator ist Teil des Engine-Ports (ADR-145) und damit isoliert testbar.
- Externalizer-Schwellen bleiben bewusst char-basiert (keine Token-Präzision nötig).
