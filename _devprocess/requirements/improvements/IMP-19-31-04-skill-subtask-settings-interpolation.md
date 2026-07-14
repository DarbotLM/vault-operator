# IMP-19-31-04: Skill-Subtasks erhalten Settings-Werte nicht (Interpolations-Lücke)

## Reasoned exception

57 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

**Priorität:** P2 (Fund aus Review-Workflow 2026-07-08, Simulation-Lens)
**Feature-Bezug:** FEAT-19-31 (Skill-Suite), EPIC-19
**Verwandt:** IMP-19-31-01 (führte die Settings ein), IMP-19-31-03 (Skill-Text-Mitigation)

## Problem

Skill-Texte wie /meeting-summary weisen den Agenten an, den
Settings-Wert `vaultIngest.templates.meetingSummaryTemplate` zu
"prüfen". Es gibt aber keinen Mechanismus, über den ein Skill-Subtask
diesen Wert erhält:

1. `composeSubtaskMessage` (`src/core/tools/agent/InvokeSkillTool.ts:281`)
   injiziert nur Skill-Body und args, keine Settings.
2. `evaluate_expression` exponiert nur `ctx.vault` und
   `ctx.requestUrl` (`src/core/tools/agent/EvaluateExpressionTool.ts:47`),
   keine Plugin-Settings.
3. Kein Settings-Read-Tool in den allowedTools der Ingest-Skills.
4. Der Platzhalter `{activeNote}` im Skill-Text wird ebenfalls
   nirgends interpoliert; der System-Prompt glossiert nur
   `{activeFile}` (`src/core/prompts/sections/vaultContext.ts:31`).

Folge: Der Agent muss improvisieren (data.json-Pfad raten,
search_files-Detour) oder still auf den Inline-Default degradieren.
Betroffen sind alle Skills, die auf `vaultIngest.templates.*`
verweisen: meeting-summary, ingest, ingest-deep.

Mitigation seit IMP-19-31-03: der meeting-summary-Skill-Text
degradiert definiert auf den Inline-Default und verbietet die Suche.
Das User-konfigurierte Template wird dadurch aber ignoriert, wenn der
Aufrufer den Pfad nicht kennt.

## Scope (Vorschlag)

`InvokeSkillTool.composeSubtaskMessage` interpoliert beim Skill-Start
einen kleinen Input-Kontrakt in die Subtask-Message:

- `{activeNote}` -> Pfad der aktiven Note (falls vorhanden).
- `vaultIngest.templates.*` -> aufgelöste Setting-Werte für die drei
  Template-Pfade (nur wenn der Skill-Body sie referenziert).

Alternative: Werte als strukturierte args übergeben und in den drei
Skill-Texten einen Inputs-Abschnitt deklarieren.

## Akzeptanzkriterien (Entwurf)

| ID | Criterion | Status |
|---|---|---|
| AC-01 | Skill-Subtask kennt den meetingSummaryTemplate-Pfad ohne Raten | open |
| AC-02 | {activeNote} ist im Subtask aufgelöst oder als arg übergeben | open |
| AC-03 | Tests für die Interpolation (leeres Setting, gesetztes Setting) | open |

## Out of Scope

- Generisches Settings-Read-Tool für Agenten (Security-Fläche).
- Templater-Kompatibilität.
