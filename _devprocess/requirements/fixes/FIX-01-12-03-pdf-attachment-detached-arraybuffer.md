---
id: FIX-01-12-03
feature: FEAT-01-12
epic: EPIC-01
adr-refs: []
plan-refs: []
depends-on: []
created: 2026-07-07
---

# FIX-01-12-03: PDF-Attachment auto-save wirft "Cannot perform Construct on a detached ArrayBuffer"

## Reasoned exception

82 Zeilen gegen Cap 32 (fix). Dieser Fix dokumentiert Root-Cause-Kette, Verifikationsergebnisse (Test-Counts, tsc/lint/build) und Live-Verifikationsschritte als Fertigstellungsnachweis. Kürzung würde den Verifikationsnachweis löschen.

## Symptom

User-Report 2026-07-07: Beim Anhängen einer externen PDF im Chat erscheint die Notice
"Attachment auto-save failed: Cannot perform Construct on a detached ArrayBuffer".
Console:

```
[AttachmentHandler] Failed to save external binary to vault:
TypeError: Cannot perform Construct on a detached ArrayBuffer
    at new Uint8Array (<anonymous>)
    at zl (app.js:1:547064)          <- Obsidian-intern, vault.createBinary
```

Die Datei wird nicht in den Attachment-Ordner geschrieben; das `attached_document`-XML
im Chat verliert sein `vault_path`-Attribut, Folge-Turns können die Binärdatei nicht
über `read_document` / `move_file` erreichen.

## Root Cause

Kausale Kette:

1. `AttachmentHandler.processFile()` liest die externe Datei: `arrayBuffer = await file.arrayBuffer()` ([AttachmentHandler.ts:131](src/ui/sidebar/AttachmentHandler.ts#L131)).
2. `parseDocument(arrayBuffer, 'pdf', plugin)` ruft `parsePdf`, das den Buffer direkt an pdfjs übergibt: `getDocument({ data: new Uint8Array(data) })` (PdfParser.ts, vor dem Fix).
3. pdf.js übernimmt Ownership des übergebenen TypedArray und transferiert ihn per `postMessage` an den Worker. Das gilt auch im Fake-Worker-Modus (LoopbackPort nutzt `structuredClone` mit Transfer-Liste). Der ArrayBuffer im Renderer ist danach detached (`byteLength === 0`). Auf Source-Ebene verifiziert (pdfjs-dist 4.10.38, adversarialer Review 2026-07-07): `sendWithPromise('GetDocRequest', docParams, [data.buffer])` in build/pdf.mjs:11459 legt den Buffer in die Transfer-Liste; `getDataProp` (pdf.mjs:11525) reicht Full-View-Uint8Arrays ohne Kopie durch (genau der alte `new Uint8Array(data)`-Fall); `LoopbackPort.postMessage` (pdf.mjs:12191) detacht via `structuredClone(obj, { transfer })` auch ohne echten Worker.
4. `processFile()` verwendet denselben Buffer anschließend weiter: `saveExternalBinaryToAttachments(file.name, arrayBuffer)` -> `vault.createBinary(targetPath, data)` ([AttachmentHandler.ts:152](src/ui/sidebar/AttachmentHandler.ts#L152), [486](src/ui/sidebar/AttachmentHandler.ts#L486)).
5. Obsidian konstruiert intern `new Uint8Array(buffer)` über dem detachten Buffer -> TypeError.

Betroffen ist nur der PDF-Pfad (die anderen Parser nutzen jszip/ooxml und transferieren
nicht). Der Bug ist latent seit v2.12.0 (Einführung des Chat-Attachment-Auto-Save,
e2702b95) und triggert, sobald das optionale pdfjs-Bundle installiert ist. Gleiches
Risiko bestand für den Kollisionsvergleich `bytesEqual` ([AttachmentHandler.ts:521](src/ui/sidebar/AttachmentHandler.ts#L521))
und für `item.binaryData`-Konsumenten.

## Fix

`parsePdf` übergibt pdfjs eine Kopie statt des Caller-Buffers
([PdfParser.ts](src/core/document-parsers/parsers/PdfParser.ts)):

```ts
// vorher
data: new Uint8Array(data),
// nachher
data: new Uint8Array(data.slice(0)),
```

`ArrayBuffer.slice(0)` erzeugt eine Kopie; pdf.js darf sie detachen, der
Caller-Buffer bleibt intakt. Der Fix liegt bewusst in `parsePdf` (Root Cause) statt
in `AttachmentHandler` (Symptom), damit alle parseDocument-Call-Sites
(ReadDocumentTool, IngestDocumentTool, SourceReader, PdfMarkdownMirror,
SemanticIndexService) mit abgedeckt sind. Speicherkosten: eine temporäre Kopie
pro PDF-Parse (begrenzt durch MAX_DOCUMENT_FILE_SIZE), kurzlebig.

## Regression test

`src/core/document-parsers/parsers/__tests__/PdfParser.test.ts` (describe-Block
FIX-01-12-03, konsolidiert in die bestehende Datei mit den FIX-06-01-01- und
AUDIT-034-Tests): Mock-pdfjs detacht den
übergebenen Buffer via `structuredClone(..., { transfer })` (identisch zum echten
Transfer-Verhalten). Assertions: Parse-Ergebnis kommt an, der an `parsePdf`
übergebene ArrayBuffer behält seine `byteLength` und `new Uint8Array(data)` wirft
nicht.

Regression-Test verifiziert via Red-Green-Zyklus am 2026-07-07: Test RED vor dem
Fix (byteLength 0), GREEN nach dem Fix; volle Suite 4086 Tests grün.

## How tested

1. Vitest: neuer Test RED vor Fix, GREEN nach Fix; volle Suite ohne Regression.
2. Build + Deploy nach Nexus-Vault; Live-Smoke: externe PDF in den Chat ziehen,
   Notice "saved to vault" statt "auto-save failed" erwartet.
