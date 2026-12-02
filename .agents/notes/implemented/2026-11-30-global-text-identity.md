# Note: One text map for the whole document

Status: implemented

*[中文](2026-11-30-global-text-identity_zh.md)*

## Problem

A text fake was scoped by a per-column signature built from the header, language and suffix width — buckets looked like `text|zh|姓名|1`. The same name in two sheets, under two headers, or under no header at all produced different fakes, so cross-sheet consistency was impossible by construction. The suffix width came from each column's cell count, which kept the signature moving and made an undersized column a capacity error rather than a mapping.

## Decision

Text identity is the original string alone. Every text value — in a text column, in a mixed-type column, on any sheet, with or without a header — is stored in one bucket, `maps['text']`, keyed by `keyOf(original)`. `sigOf()` returns the constant `'text'`; the header, language and prefix are no longer part of identity. The first sighting decides the fake's prefix (the field name, or `文本` when there is no header); later sightings reuse the fake and its prefix wherever they appear. Mixed mode was later removed, so a mixed-type column sends all its values here ([decision](2026-11-30-remove-mixed-mode.md)).

The suffix is fixed: five Crockford base32 characters (`0-9A-HJKMNP-TV-Z`), 32^5 = 33,554,432 slots, 32× the 1,048,576-row sheet cap. There is no digit setting, no per-column sizing and no capacity error; `genText` retries against every fake already issued in `maps['text']` and throws only if the space is genuinely exhausted.

This is a breaking change. `migrateVault` and its branches are gone, and the vault is `v: 4`: any other version is refused at load ([decision](2026-11-30-drop-legacy-vault-reads.md)), so old buckets are neither read nor rewritten. A range without a signature never falls back to another bucket; those cells count ambiguous.

## Alternatives considered

**Keep per-column or per-sheet keys.** Rejected: it is the current bug — the same text value gets a different fake on each sheet, and keying `settings` by sheet and position would not fix values that appear in several places.

**Keep digit sizing but make the bucket global.** Rejected: the width would be decided by whichever column saw the value first, so the fake's shape would depend on history; a later column with more rows would still need a wider suffix, and the capacity error would return. A fixed width removes both the setting and the failure mode.

**Migrate old `text|…` buckets into `text`.** Rejected: two old buckets can map the same fake to different originals, so a merge must either drop records or rename fakes — both corrupt existing areas. The project is in its breaking-change phase, so old vaults are refused instead ([decision](2026-11-30-drop-legacy-vault-reads.md)).

## Consequences

Cross-sheet, cross-header and headerless occurrences of a text value now share one fake, and the prefix is whatever the first occurrence saw — a later column with a different header keeps the earlier prefix. The `text` bucket grows with distinct text values and is bounded only by the 33.5-million-slot suffix space; `pruneUnusedBuckets()` keeps it alive only while a recorded range references it.

The pane's digit field and its sizing logic are gone; the help text and the sample describe the fixed shape. Engine group [23] pins cross-sheet, headerless and mixed-type sharing, [21] the fixed alphabet and width, [30] the version gate that refuses other builds, and [41] the ambiguous no-signature record.

Numeric identity is not part of this change and stays per-signature: the same number in two columns with different ranges still gets two different fakes. That redesign is deferred, not decided.
