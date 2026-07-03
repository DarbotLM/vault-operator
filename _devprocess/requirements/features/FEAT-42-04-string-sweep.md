# FEAT-42-04: String-Sweep hartcodierter UI-Strings nach t()

> Status/Phase im BACKLOG. Epic: EPIC-42. Depends-on: FEAT-42-01.

## Anforderung

Alle UI-sichtbaren hartcodierten Strings (~250-400: ~69 setName, ~55 setDesc,
~80+73 Notices, ~157 text:-Literale, Fehlertexte in testModelConnection.ts)
werden durch t()-Keys ersetzt, damit P4-Übersetzungen die gesamte Oberfläche
abdecken.

## Vorgehen (mechanisch, batched)

1. Inventar-Skript (ripgrep -> CSV): Muster new Notice(', .setName(',
   .setDesc(', .setPlaceholder(', .setButtonText(', .setTooltip(', .setText(',
   text: ', aria-label. Ausschlüsse: src/core/prompts/**, src/core/tools/**
   (LLM-facing), __tests__, CSS-Klassen/Icon-Namen/IDs.
2. Codemod unter scripts/i18n/ (nicht gebundelt): Literal -> t('key') plus
   en.ts-Eintrag im passenden Namespace-Block. Template-Literals (~130)
   halbautomatisch mit Diff-Review.
3. Key-Konvention: settings.<tab>.<label> (+Desc/Placeholder),
   notice.<domain>.<event>, ui.<component>.<element>, modal.<name>.<element>.
4. ESLint no-restricted-syntax-Guards (Notice-/setName-/setDesc-Literale),
   warn während Sweep, error danach.
5. Batches: 3a src/ui/settings/**, 3b Modals+edit-review+sidebar-Komponenten,
   3c AgentSidebarView.ts+inline chat, 3d core-Notices. Build+Deploy je Batch.

## Akzeptanzkriterien

- Inventar-Skript meldet 0 offene Kandidaten (außer dokumentierter Whitelist).
- npm run lint grün mit Guards auf error; Suite grün; UI-Smoke unauffällig.
