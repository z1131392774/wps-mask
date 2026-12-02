# Note: The interval never fills up, and permutations are random cycles

Status: implemented

*[中文](2026-11-24-no-rotation-on-full-interval_zh.md)*

## Problem

After learning that numeric columns are permuted as a whole inside the interval, the user asked whether that means the masked data still shows characteristics of the original — and separately, why the distinct count is needed at all when counting cells is enough.

The first question was right, and worse than expected. `assignExact()` runs when the distinct values exactly equal the integers in the interval; it sorts the originals, sorts the slots, and shifts by r. The interval defaults to the data range, so when the column tiles it the two lists are the same set, and the result is **the original column rotated**:

```
IDs 1~300 → fakes 293,294,…,300,1,2,…,292
sorted, identical to the original   → same multiset, same frequencies
position delta is 292 everywhere    → a substitution cipher with one parameter
know any one real ID                → all 300 rows invert correctly
```

Ages 20~40, each once, behave the same way (shift 6). Sequential IDs and narrow integer columns — ages, ratings, 1~N codes — all land on this path.

The second question does not hold in number mode: capacity there is *how many integers the interval holds*, and one-to-one needs a slot per distinct original. Cell count is a safe upper bound mathematically, but sizing by it alone wrecks the interval: 44 age cells would need 44 slots, turning 20~40 into 20~63 and mapping someone to 57. A later change answered that with a floor rather than a percentage (see Decision). Text mode used to size by cells because its capacity was 10^digits; that rule has since been replaced by a fixed suffix ([one text map](2026-11-30-global-text-identity.md)). The numeric asymmetry is now recorded here and in the README.

## Decision

Three changes, none sufficient alone:

1. **Leave empty slots in the default interval.** The numeric branch of `defaultCfg` no longer aims for "just enough": `target = max(1024, n + floor(n/2))` slots, where `n` is the column's count of real numbers, and the upper bound grows only when the data span holds fewer. Because `target` always exceeds `n`, the fill-up path cannot happen under automatic mapping and now belongs to a hand-narrowed interval alone. This replaced the 1.1× rule on 2026-11-30: the user asked for Java-container growth instead of a percentage, with a fixed floor so small columns cannot come up short, and no distinct count in the default path.
2. **Decimal columns get spare slots too.** The spare-slot rule only lived in the integer branch, so `20.1 / 20.2 / 20.3` filled its three slots exactly and the first mask died on the last value hitting its own original (`genNumber` reporting "数值区间不够用"). `defaultCfg` and `widenInterval` now count slots with `slotsOf(min, max, step)` — step 1 for integers, 10^-dec for decimals — and require at least one spare slot, so "exactly full" no longer counts as enough.
3. **Permute as a random cycle.** `assignExact` shuffles the slots with `sattolo()` before pairing: the result is a single cycle, which has no fixed points for length ≥ 2 and leaves no constant offset. This is the path taken when someone narrows the interval by hand until it just fits.

The interval is part of `sigOf()`, so growing it changes the signature — the union plus `absorbBucket()` work from the previous round covers that: records move, old fakes stay valid, new values come from a wider space. No extra migration path was needed.

## Alternatives considered

**Spare slots only, keep the shift.** Not enough: narrowing the interval in the pane until it just fits still degrades to a rotation, and "exactly full" is an easy state to reach in the pane.

**Random cycle only, no spare slots.** Not enough: the sorted multiset still equals the original, so the frequency profile leaks (even though it is no longer invertible from one known value).

**Size the interval by cell count** (the user's suggestion). Rejected at the time: 44 cells demand 44 slots, so 20~40 becomes 20~63 and someone is 57. Reversed on 2026-11-30: cell count now sizes the interval, with a 1024-slot floor that makes the wide range deliberate. The distinct count is no longer a capacity rule, only the narrowed-interval checks described above.

**Give the lower bound headroom too.** Not done: lowering an amount range produces negative fakes and lowering an age range produces 2-year-olds, and whether that is plausible depends on the field. The residual is documented instead: the interval's minimum and maximum still equal the data's, and can be observed.

## Consequences

`engine.js` gains `sattolo()`; the numeric branch of `defaultCfg` sizes by cells; `assignExact` loses the offset. Intervals are now far wider than the data (ten ages 20~40 become 20~1043; 1,000 numbers get 1,500 slots) — the user accepted the width in exchange for never running out. Distinct values survive only in `numberCapacityHint()` and the `assignExact()` call.

Areas already masked in existing documents do not change: that history cannot be recalled, and the fix only affects values written from now on. Saved intervals are recomputed on the next hydrate through the union and spare-slot rules, with records carried along.

A randomized sweep backed this up: three sheets in sequence, same header, 1~150 values each, spanning contiguous, sparse, narrow, wide, offset, one- and two-decimal and negative data — 3000 runs, no throws. A second sweep of 400 two-sheet runs checked the invariants (no fixed points, unique fakes per column, one fake per original across sheets, exact reversion) — all held. That sweep is what surfaced the decimal first-batch failure, which is unrelated to the rotation leak but comes out of the same capacity test.

Tests: group [16] now narrows the interval by hand to force the permutation path and asserts that the position delta is not constant (the old assertion — no fixed points — was satisfied by a rotation too); group [26] runs 300 IDs through the default path and asserts the 1024-slot floor (`max` 1024), unique fakes, no fixed points, a sorted list different from the original, and a non-constant delta; [24] expects 20~1043 after a first batch narrowed to 20~40, [25] 100~1123, and [27] 20.1~122.4. The README's encryption-limits section gained "what the fakes still reveal", spelling out the residuals: min/max, row count, blank positions, row order, and the shape of text values.
