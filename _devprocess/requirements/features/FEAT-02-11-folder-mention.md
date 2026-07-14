# FEATURE: Folder-Mention via `@`

## Reasoned exception

124 Zeilen gegen Cap 65 (feature). Diese Feature-Spec entstand vor der DIA-3.6.0-Cap-Kalibrierung und trägt Success-Criteria, NFRs und Architecture-Considerations, die die Architektur-Phase und der Coding-Handoff brauchten. Kürzung würde Nachvollziehbarkeit für den Implementierungsstand verlieren.

**Source:** `src/ui/sidebar/AutocompleteHandler.ts`, `src/ui/sidebar/AttachmentHandler.ts`

## Summary
Extends the `@` autocomplete in the chat textarea so that a folder (not only a
single file) can be attached as context. On selection the folder is emitted as
a **manifest attachment**: an `<attached_folder>` XML block containing the list
of contained file paths but no file contents. Individual files are read
on-demand by the agent through the existing `read_file` / `read_document` tools.

Two selection modes are exposed in the suggest dropdown:

- **recursive** (default): all files in the folder and every sub-folder
- **top-level only**: only direct children of the folder

## How It Works

### Trigger & Suggest Rows

When the user types `@<query>` in the textarea, the AutocompleteHandler already
lists matching markdown files (existing behaviour, unchanged). After the file
matches, the handler additionally scans every `TFolder` in the vault whose path
contains the query (case-insensitive) and appends one or two rows per folder:

1. **Row A (always shown):** `label = <name>/`, `sub = @<path> - recursive (N files)`,
   `tag = 'Folder'`. Selecting this row calls
   `addVaultFolder(folder, { recursive: true })`.
2. **Row B (only if the folder has sub-folders):** `label = <name>/`,
   `sub = @<path> - top-level only (M files)`, `tag = 'Folder'`. Selecting this
   row calls `addVaultFolder(folder, { recursive: false })`.

File-count numbers are computed cheaply from `TFile`-children (no read). The
combined popup is capped at 10 slots: files rank first, folder rows second,
so a folder-heavy vault subtree does not push single-file matches out of view.

### Manifest Attachment

`AttachmentHandler.addVaultFolder()` walks the folder (BFS for recursive, direct
children for top-level), filters by the same extension whitelist that
`AttachmentHandler` already uses for OS-file-picker attachments
(`BINARY_DOCUMENT_EXTENSIONS` + text/markdown extensions), and emits a
`ContentBlock` of shape:

```
<attached_folder path="Notes/Projects" recursive="true" file_count="42" total_bytes="187432">
Notes/Projects/README.md
Notes/Projects/2026/kickoff.md
Notes/Projects/2026/canvas.pdf
...
</attached_folder>

[Folder listing only. Read individual files with read_file path="..." or
read_document path="..." -- do NOT assume file contents from the path alone.]
```

The trailing hint is part of the block content and teaches the agent to actively
read specific files instead of hallucinating from the path alone.

Hard caps:

- **max 500 files** listed per manifest: overflow is truncated, the manifest
  vermerkt `showing first 500 of N (cap)`.
- **per-turn `contextCharsUsed` budget** (FEAT-24-03, 64k chars) is honoured:
  the manifest text competes with other text attachments for the same budget;
  invariant `budgetRemaining() >= 2000` still holds so the manifest is never
  fully zero-sized.

### Chip Rendering

The folder attachment renders in the chat input chip-bar and in the sent
user-message bubble as a chip with icon `folder-tree` (recursive) or `folder`
(top-level) and text `<name>/ (N)`. The chip has the same remove button as
regular attachments.

### Lazy Read via Existing Tools

When the agent needs the contents of a specific file listed in the manifest,
it calls `read_file` with `path=<vault_path>` or `read_document` with
`path=<vault_path>`. Both tools already accept arbitrary vault paths without
requiring the file to be pre-registered as an attachment
(`ReadFileTool.ts:97`, `ReadDocumentTool.ts:201`). No new tool wiring is
needed.

## Key Files
- `src/ui/sidebar/AutocompleteHandler.ts`: folder candidates in `@` suggest
- `src/ui/sidebar/AttachmentHandler.ts`: `addVaultFolder()`, manifest builder,
  chip metadata
- `src/ui/AgentSidebarView.ts`: wire-up of the new folder callback and chip
  rendering in the sent-user-message bubble
- `src/i18n/locales/en.ts` + eight language packs: new i18n keys
- `src/core/tools/vault/ReadFileTool.ts` (unchanged, reused): lazy read
- `src/core/tools/vault/ReadDocumentTool.ts` (unchanged, reused): lazy read
  for binary formats

## Dependencies
- `App.vault.getAllLoadedFiles()` / `getFiles()`: folder + file discovery
- `TFolder` type from Obsidian API: `instanceof` checks (no `as TFolder`)
- `BINARY_DOCUMENT_EXTENSIONS` from `src/core/document-parsers/types.ts`:
  extension whitelist source of truth
- `TOTAL_ATTACHMENT_CHAR_BUDGET` (FEAT-24-03): per-turn budget shared with
  existing text attachments

## Configuration
No settings. The feature is always available; behaviour is chosen per attachment
via the two suggest rows.

## Known Limitations / Edge Cases
- **500-file cap per folder**: larger folders are silently truncated with a
  notice in the manifest. Users can attach individual sub-folders separately if
  the cap bites.
- **Path-list only**: the manifest carries no file previews, no first-line
  excerpts, no metadata beyond `total_bytes`. Agents that need content must
  round-trip through `read_file` / `read_document`.
- **No fuzzy folder search**: the query filter uses `path.includes(query)`,
  same as the existing file mention.
- **VaultFilePicker unchanged**: the floating multi-select picker still lists
  files only. Folder attachment is available only through the `@` autocomplete
  in this iteration.
- **OS-file-picker unchanged**: dragging or picking an OS folder is a
  non-goal; folder attachment is a vault-only concept.
- **`configDir` fallback**: folder discovery uses the standard Obsidian vault
  API and inherits its behaviour for hidden folders (unchanged from existing
  `getAllLoadedFiles()` semantics).
