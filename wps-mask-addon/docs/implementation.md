# Engine implementation details

*[中文](implementation_zh.md)*

The contracts behind [AGENTS.md](../AGENTS.md); read this before changing generation, classification or the vault.

## One-to-one mapping

The table is keyed `n:`/`s:`/`b:` ; probe `used[keyOf(candidate)]`, not `used[rawValue]`; a collision reverts wrongly. `looseOf()` only compares host read-backs, never bucket lookups.

Distinct values are counted only to reject a too-narrow interval and to permute an exact fit: `sattolo()` (one cycle, no fixed points); value-by-value generation forces the last onto itself, a fixed offset is a rotation. `assignExact` checks the span first: 1,000,000 ceiling, non-finite rejected, too wide falls back to random; too small fails naming column and header.

## Column modes

A column is number only when every non-blank value is a number; one string makes the whole column text, so its numbers are masked as text rather than coerced. Text fakes come from the shared `text` bucket as prefix plus five base32 characters. Revert prefixes strings with `'`, the text marker, so `008081` survives a General cell; the write-failure rollback reuses `textForWrite`.

## Vault format

`M1:`, `sigOf()` and `KEY_TEXT` are read by existing documents; change one and old buckets stop matching. The vault is versioned (`v: 4`) and only that version loads: any other value is rejected at load with an error naming it, and nothing is migrated or rewritten. Every `sigOf()` field must change the output; a signature-only change silently renames everyone, as `lang` did. Text has one constant signature, `text`: identity is the original value, so the same string reuses one fake everywhere ([notes](../../.agents/notes/implemented/2026-11-30-drop-legacy-vault-reads.md)).

`min`/`max` are data, not policy: union with the batch, grow only, then `absorbBucket()`. Keep a bucket ranges reference; a missing one never falls back to the global index — those cells are ambiguous. `pruneUnusedBuckets()` drops unreferenced buckets; a recorded range keeps its bucket.

Saving is one write after a verified backup: old ciphertext to B, read back, new to A, read back and compared; failure rolls back or keeps the backup. Mapping, areas, settings and marks share it; `prepareMask` paints, `abortMask` restores borders if the save fails. `checkWritten()` re-reads each cell (loose), so a dropped write fails the batch. A failed rollback keeps base records plus `partial` per unrestored column (planned fake, original key, signature); revert compares each cell with the fake, never through a bucket.

## Masked-area outline

`outlineAreas(vault)` unions row intervals per column (overlaps and adjacent records merge, signatures ignored), then identical-union adjacent columns. `readEdge()` returns `null` when style, weight or colour is missing: a mixed edge is unknown, never painted or guessed. `clearMarkedEdge()` clears only marker-style cells, halves a mixed edge, and gives up after 4,096 blocks. The colour is the packed integer `15547004` (R124 G58 B237, #7C3AED); the hex literal reaches the host byte-reversed, measured red on device. `clearEdge()` writes colour, weight, then style, because weight can force the style back to solid. `refreshSheetMarks()` restores recorded styles, paints only known edges, and rolls a half-painted area back.

## Pane and ribbon rendering

Clearing the records is a ribbon action, not a pane one: `MaskQuickClearRecords` refuses a read-only document, asks for confirmation (an unavailable dialog means no), calls `Engine.dropVault`, and reports per-sheet cleanup failures. The pane's delete control is gone.

The fallback layout avoids flex `gap` and CSS variables: the embedded browser is unknown. Grid is enhancement only (`@supports`); old engines keep the fallback. The pane shows type, a sample, parameters; counts live in the status bar. Icons are SVG in `assets/icons/`, PNG via `tools/make-icons.mjs`; only `getImage` works. Screenshot 260/300/380 px with `node tools/preview-pane.mjs`.
