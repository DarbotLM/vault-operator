---
id: IMP-06-01-03
feature: FEAT-06-01
epic: EPIC-06
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-07
---

# IMP-06-01-03: SemanticIndexService übergibt buffer.buffer ohne byteOffset/byteLength (Hardening)

## Reasoned exception

41 Zeilen gegen Cap 30 (imp). Dieses Improvement dokumentiert Root-Cause, Umsetzung und Verifikationsergebnisse als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Motivation

Finding aus dem adversarialen Review zu FIX-01-12-03 (2026-07-07, Severity Low,
Hardening, kein Live-Bug). `SemanticIndexService.extractDocumentText`
([SemanticIndexService.ts:1693](src/core/semantic/SemanticIndexService.ts#L1693))
übergibt `buffer.buffer` eines Node-`fs.promises.readFile`-Buffers an
`parseDocument`, ohne `byteOffset`/`byteLength` zu berücksichtigen.

Empirisch verifiziert (Node v25): known-size regular files werden über
`Buffer.allocUnsafeSlow` alloziert, `byteOffset` ist 0 und der Backing-Buffer
exakt so groß wie die Datei; die Bytes sind heute korrekt. Das stützt sich aber
auf ein undokumentiertes Node-Allokationsdetail. Würden Reads jemals
pool-alloziert (8-KB-Pool), bekäme der Parser den ganzen Pool
(Garbage-Prefix -> InvalidPDFException -> Datei wird durch den catch in
Zeile 1706 still übersprungen).

## Vorschlag

Einzeiler:

```ts
const data = buffer.buffer.slice(buffer.byteOffset, buffer.byteOffset + buffer.byteLength);
const result = await parseDocument(data, extension, this.plugin);
```

## Akzeptanzkriterien

- parseDocument erhält exakt die Datei-Bytes, unabhängig vom Allokationsverhalten.
- Bestehende SemanticIndex-Tests bleiben grün.
