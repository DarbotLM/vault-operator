# IMP-19-31-03: /meeting-summary Frontmatter auf OKF-Schema + Template-Miss-Härtung

## Reasoned exception

79 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

**Priorität:** P1 (Live-Fund 2026-07-08: Skill produzierte falsches Frontmatter, User-Vault nutzt OKF)
**Feature-Bezug:** FEAT-19-31 (Skill-Suite), EPIC-19
**Verwandt:** IMP-19-31-01 (konfigurierbare Templates), IMP-19-31-02 (Block-Ref-Härtung), IMP-19-31-04 (Settings-Interpolation)

## Problem

Live-Fund 2026-07-08: /meeting-summary scheiterte im Nexus-Vault mit
`read_document`-Fehler auf `Inbox/Untitled.md` und irrte danach über
`search_files` umher.

Diagnose in zwei Teilen:

1. **Kein neuer Code-Bug.** Obsidian lief seit 2026-07-05 ohne
   Plugin-Reload. Der in-memory Code war pre-3.2.2 (ohne
   FIX-PERF-46 read_document-Plaintext-Fallback), die materialisierte
   Vault-SKILL.md war Stand 2026-06-30 (ohne die read_file-Pflicht
   aus IMP-19-31-02). Kette: alter Skill-Text -> Agent wählt
   read_document -> alter Code wirft "Unsupported format" ->
   search_files-Detour.
2. **Echtes Loch im Frontmatter-Pfad.** Das Setting
   `vaultIngest.templates.meetingSummaryTemplate` zeigte auf
   `Tools & Settings/Templates/Meeting-Notiz Template` (ohne `.md`,
   Datei OHNE Frontmatter-Block). Der Skill definierte für diesen
   Fall kein Verhalten, und der Inline-Default war das alte deutsche
   Schema (`Zusammenfassung`/`Datum`/`Personen`/...) statt des
   OKF-Schemas des Vaults.

## Scope

- Skill-Frontmatter-Kontrakt auf OKF umstellen: `uid`, `title`,
  `description`, `resource`, `tags`, `type: [meeting]`, `moc`,
  `related`, `timestamp` mit Feld-Füllregeln (uid-UUID via
  evaluate_expression, timestamp `YYYY-MM-DD`, related nur
  zweifelsfrei).
- Merge-Regeln: genau ein Frontmatter-Block, in-place ergänzen,
  leere/Platzhalter-Felder gelten als fehlend, Fremdfelder bleiben,
  Templater-Syntax wird nicht übernommen.
- Template-Miss-Härtung: extensionsloser Setting-Pfad bekommt genau
  einen `.md`-Retry; jeder andere Fehlfall degradiert auf den
  Inline-Default. Verbot, per `search_files` nach dem Template zu
  suchen.
- `read_document`-Verbot auf alle Vault-Notes generalisiert;
  `search_files` nur noch für die Block-Ref-Verifikation.
- Bundled Meeting-Templates (de/en) auf OKF umgestellt, Code-Block-
  Wrapper ums Transkript entfernt (Block-Ref-Killer).
- Vault-Template `Meeting-Notiz Template.md` und materialisierte
  Vault-SKILL.md direkt aktualisiert.

## Akzeptanzkriterien

| ID | Criterion | Status |
|---|---|---|
| AC-01 | Inline-Default im Skill ist das OKF-Schema mit type=meeting | done |
| AC-02 | Alle 9 OKF-Felder haben eine Füllregel im Skill | done |
| AC-03 | Template ohne Frontmatter-Block und File-not-found degradieren definiert auf Inline-Default | done |
| AC-04 | Extensionsloser Setting-Pfad: genau ein .md-Retry vorgeschrieben | done |
| AC-05 | bundled-templates de/en Meeting-Templates tragen OKF-Frontmatter ohne Code-Block-Wrapper | done |
| AC-06 | Vault-Kopie der SKILL.md byte-identisch zum Bundle (bis auf source-Zeile) | done |
| AC-07 | 3-Agenten-Review-Workflow: Deploy-Kette pass, Simulation-Mediums gehärtet | done |

## Out of Scope

- Settings-Wert-Interpolation in Skill-Subtasks (IMP-19-31-04).
- OKF-Umstellung der Quelle/Notiz-Templates für /ingest und
  /ingest-deep (eigene Welle, User-Entscheid ausstehend).

## Files

- `bundled-skills/meeting-summary/SKILL.md`: OKF-Frontmatter-Kontrakt,
  Merge-Regeln, Template-Miss-Härtung, Verboten-Liste erweitert.
- `bundled-templates/notes/de/Meeting-Notiz Template.md`: OKF.
- `bundled-templates/notes/en/Meeting Note Template.md`: OKF.
- Vault (außerhalb Repo): `Tools & Settings/Templates/Meeting-Notiz
  Template.md` + `.vault-operator/data/skills/meeting-summary/SKILL.md`.

Verifikation: Build+Deploy grün, 63 Tests der skill-nahen Suites
passed, Review-Workflow (3 Agenten) Deploy-Kette pass.
