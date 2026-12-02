# Note: Remove mixed mode

Status: implemented

*[中文](2026-11-30-remove-mixed-mode_zh.md)*

## Problem

Mixed mode existed to keep a number's masked value numeric in a column that also contains text. It cost a second configuration (`num`), a second signature (`mixed`), a per-cell bucket switch, a revert fallback when a `mixed` range could not resolve a text fake, a separate numeric-need count, and automatic widening of the numeric sub-interval for later batches. All of that served a property masking does not need: the value only has to stop being the original, and the vault key records the original's type, so a text fake still reverts to a number. After text became one document-wide map, the branch also hid the rule it was supposed to express: a column is either all numbers or it is text. The user asked why mixed mode existed at all and told us to remove it.

## Decision

`guessMode()` returns `number` only when every non-blank value is a number; one string makes the whole column `text`, and `defaultCfg()` produces no other mode. The pane offers number, text and leave alone. `mixed` leaves `sigOf()`, `defaultCfg()`, `prepareMask()`, `sample()` and the internal generator export; `genMixed()`, the numeric sub-config, `usedNumberSlotIndexes()`, `fitNumberCfgToUsed()` and the per-cell bucket switch are deleted. A saved `mixed` setting is rejected, not renamed. New masks write only `text` or `num|…` buckets. The vault is `v: 4` and loads no other version ([decision](2026-11-30-drop-legacy-vault-reads.md)), so nothing written by the mixed-mode build is read.

A `mixed` range from an older build is not reverted: that vault is refused at load and must be restored and cleared with the build that wrote it.

## Alternatives considered

**Keep mixed for numeric fidelity.** Rejected: once any cell in the column is text, the host treats the column as text anyway; keeping some fakes numeric buys no validity and brings back a per-cell dispatch. Reverting a text fake to a numeric original already works because the key stores the type.

**Treat `mixed` as an alias for text in the format.** Rejected: it leaves two names for one behavior in signatures and settings. The standing rule is to delete the old path, not to stack aliases.

**Migrate old `mixed` buckets into `text` or number buckets and bump `v`.** Rejected: no retired mode is migrated, and a merge can give one fake two owners. Old vaults are refused outright ([decision](2026-11-30-drop-legacy-vault-reads.md)), so a merge would only add a second reader for data nothing can load.

**Rewrite old `mixed` ranges as text ranges on load.** Rejected: that rewrites the vault and can collide a text fake with a numeric fake; no load path exists for those vaults anyway.

## Consequences

A column that mixes numbers and text now masks every value as text, and revert writes each original back with its recorded type. The pane, README, behavior page and `AGENTS.md` describe two modes. Engine group [17] pins the text fallback and group [23] the cross-sheet identity with a numeric value in the column. Groups [70] (mixed interval capacity), [71c] and [72c] (mixed rollback snapshots) are removed with the mode; [69] and [75], which pinned old `mixed` bucket reverts, are gone with legacy vault reads. Re-masking an old area is impossible until the old build restores it.
