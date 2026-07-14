# IMP-41-01-03: Volatile-Tail-Caps für alle System-Prompt-Sektionen

## Reasoned exception

46 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

> **Item**: IMP-41-01-03
> **Epic**: EPIC-41
> **Welle**: 1 (P0)
> **Status**: siehe BACKLOG.md
> **ADR**: keiner (vervollständigt ADR-062-Invariante)

## Kontext (diagnostisch)

Der System-Prompt ist nach ADR-062 in stable prefix und volatile tail geteilt (`src/core/systemPrompt.ts:69` CACHE_BREAKPOINT_MARKER). Im Tail sind heute nur zwei Sektionen begrenzt: `MemorySection` (MAX_MEMORY_CHARS 4000) und MCP-Descriptions (200 chars). Unbegrenzt sind:

- `pluginSkillsSection` (volle Form ~5000 Tokens)
- `recipesSection` (Budget existiert in RecipeMatchingService, aber kein Hard-Cap an der Prompt-Grenze)
- `customInstructions` / rules
- `vaultContext`
- `explicitInstructions`

Ein aufgeblähter Tail kostet pro Iteration unkomprimierte Input-Tokens (der Tail ist per Design NICHT gecacht) und kann bei großen Vaults/vielen Plugins den Prompt unbemerkt dominieren.

Kette: User installiert 40 Plugins -> pluginSkillsSection wächst -> jeder Turn zahlt ~5k unkachebare Tokens -> Kosten und Latenz steigen schleichend.

## Anforderungen

1. Zentrale Cap-Tabelle in `src/core/prompts/sections/sectionCaps.ts` (neu): pro Tail-Sektion ein Char-Limit mit dokumentierter Begründung. Startwerte: pluginSkills 8000, recipes 3000, customInstructions 6000, vaultContext 8000, explicitInstructions 4000, memory 4000 (bestehend, wandert in die Tabelle).
2. Kappung erfolgt an der Assembly-Stelle in `buildSystemPromptForMode` (`src/core/systemPrompt.ts:159` ff.), nicht in den Section-Buildern (die bleiben pur). Schnitt an Zeilengrenze, mit Suffix `[section truncated at N chars]`.
3. Diagnose: das bestehende Per-Section-Logging (`systemPrompt.ts:324`) markiert gekappte Sektionen.
4. Caps sind NICHT user-konfigurierbar (Wartungs-Overhead, keine sinnvolle User-Entscheidung); Konstanten mit Kommentar reichen.

## Akzeptanzkriterien

- SC-1: Eine 20k-Zeichen pluginSkillsSection erscheint mit maximal 8000 Zeichen plus Truncation-Marker im finalen Prompt.
- SC-2: Sektionen unterhalb ihres Caps sind byte-identisch zu vorher (keine Regression am Cache-Prefix).
- SC-3: Der stable prefix (vor CACHE_BREAKPOINT_MARKER) bleibt unberührt von den Caps.
- SC-4: Kappung schneidet nie mitten in einer Zeile.

## Key Files

- `src/core/prompts/sections/sectionCaps.ts` (neu)
- `src/core/systemPrompt.ts:159-348` (Assembly)
- `src/core/prompts/sections/memory.ts` (Konstante wandert in die Tabelle)

## Abgrenzung

- Keine Kappung der Message-History (dafür gibt es Microcompaction/Condensing).
- Keine Änderung an der Sektions-Reihenfolge (ADR-062-Invariante bleibt).
