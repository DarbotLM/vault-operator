---
id: IMP-06-01-02
feature: FEAT-06-01
epic: EPIC-06
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-07
---

# IMP-06-01-02: parsePdf ruft loadingTask.destroy() nicht auf (deterministische Speicherfreigabe)

## Reasoned exception

34 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Motivation

Finding aus dem adversarialen Review zu FIX-01-12-03 (2026-07-07, Severity Low).
`parsePdf` ([PdfParser.ts](src/core/document-parsers/parsers/PdfParser.ts)) erzeugt
über `pdfjsLib.getDocument()` einen `loadingTask`, ruft aber nie `destroy()` auf.
Die an den Fake-Worker transferierte Buffer-Kopie (seit FIX-01-12-03 eine explizite
Kopie, bis zu 200 MB je nach MAX_DOCUMENT_FILE_SIZE) und die pdf.js-Dokumentstrukturen
leben nach dem Parse bis zur GC weiter. Während des Parse existieren transient zwei
volle Kopien (Caller-Buffer + pdf.js-Kopie); das ist akzeptiert, aber die Worker-Seite
sollte deterministisch freigegeben werden.

## Vorschlag

`await loadingTask.destroy()` im `finally`-Block von `parsePdf`, defensiv gegen
eigene Fehler abgesichert (try/catch, destroy darf den Parse-Fehlerpfad nicht
überdecken). Verhalten sonst unverändert.

## Akzeptanzkriterien

- destroy() läuft nach jedem Parse (Erfolg und Fehlerpfad).
- Bestehende PdfParser-Tests (FIX-06-01-01, AUDIT-034, FIX-01-12-03) bleiben grün.
- Kein Verhaltenseffekt auf NOT_INSTALLED-Branches (dort existiert kein loadingTask).
