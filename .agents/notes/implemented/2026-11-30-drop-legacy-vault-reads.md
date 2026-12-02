# Note: Drop legacy vault reads

Status: implemented

*[中文](2026-11-30-drop-legacy-vault-reads_zh.md)*

## Problem

Each release kept its predecessor's records readable: `text|…`, `phone` and `mixed` buckets stayed in the format, a loose reverse index matched fakes the host had coerced, and a record without a signature fell back to a global fake index. After mixed mode, phone mode and per-column text identity were deleted, those paths served only documents written by builds that no longer exist. They kept dead bucket names in the format, a second matching rule, and a fallback that guessed an original from a fake that could belong to another column. The user asked for no more backward compatibility in this breaking-change phase and for the legacy code to go.

## Decision

`VAULT_VERSION` is 4. `tryParseVault()` loads a vault only when `v` is exactly 4 and `settings`, `ranges` and `marks` exist; anything else fails with a reason (`version` names the version, `shape` names the missing structure), and the load error reads `脱敏记录来自旧版本（v…），本加载项不再支持；请用写入它的旧版本还原并清除记录后再使用。` Nothing is migrated or rewritten, and no branch reads an older bucket.

`buildIndex()` returns `{ bySig, global }`: `bySig` is the revert target, `global` is a plain set used only to decide that a cell already holds a fake and must be skipped. Revert looks up the signature recorded on the range; a range with no signature, or one whose bucket is gone, counts `ambiguous` and is left alone — never a global fallback. `bucketUsed()`, `genNumber()`, `genText()` and `lookupMapped()` use typed keys only; `looseOf()` survives for comparing host read-backs (`checkWritten`, partial snapshots), not for bucket lookups.

A saved mode outside `number`, `text` and `keep` throws `脱敏设置不可识别：<mode>` when its settings are hydrated.

## Alternatives considered

**Keep v3 readers for one more release.** Rejected: it is the compatibility tail the project is removing; every extra release widens the set of documents that depend on it.

**Migrate old buckets on load.** Rejected: two old buckets can map one fake to different originals, so a merge must drop or rename records; the current write path would also rewrite documents nobody asked to change.

**Accept any `v` and default the missing fields.** Rejected: a missing `settings`/`ranges`/`marks` would silently start empty, so a damaged or older vault would look like a fresh one and the next save would erase what it could not understand.

**Keep the global fallback for no-signature records.** Rejected: a fake may be shared by several originals, so the fallback guesses; counting those cells ambiguous keeps the user in control.

**Keep the loose reverse index.** Rejected: it existed for coerced fakes from retired builds; without their buckets it only adds a second way to restore the wrong original.

## Consequences

A document written by an older build cannot be masked or reverted by this build: the load fails loudly, and the user must restore and clear the records with the build that wrote them.

Engine group [30] is the version gate (v3 refused, missing `v` refused, v4 loads, an unknown mode in a current vault throws), and [41] pins no-signature ambiguity without a global fallback. The legacy mixed and phone revert groups are gone, and the engine suite counts 70 groups. The docs, `AGENTS.md` and the earlier notes state the refusal instead of read-only compatibility.
