# ErrandBlobReaders

- **Kind:** observed behaviour
- **Scope:** engine (errand data block, 2768 bytes)
- **Area:** [Errands](../areas/errands.md)
- **Affects:** [Errand_LoadRecord](../functions/Errand_LoadRecord.md), [Errand_ScoreParty](../functions/Errand_ScoreParty.md), [Errand_ReactionPose](../functions/Errand_ReactionPose.md), [Errand_RollBonusLoot](../functions/Errand_RollBonusLoot.md), [Errand_ComputeRewards](../functions/Errand_ComputeRewards.md), [ErrandBlobHeader](../structs/ErrandBlobHeader.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Who reads which part of the errand data block, which parts nothing reads, and the overflow reads that happen with stock data.

## Behavior

- V: Errand_LoadRecord is the only reader of the 23-byte records; of its ten callers seven fill the shared errand row and three a local copy.
- V: record words never read by any caller: 3, 13, 14, 15, 18 and 20; words 16, 17, 21 and 22 are read only from local copies.
- V: Errand_ScoreParty index forms: category[22 c - 22 + col], type[22 t - 22 + col], Brave and Faith [5 t - 5 + (stat - 1) / 20], level score [10 t - 10 + (L - 1) / 10] into the Brave table; no bound on c or t in the code.
- V: overflow reads with stock records: type 3 with a job id below 74 reads the pad byte after the type table; type 2 with level 51..60 reads the pad byte after the Brave table; the level term of a type 3 errand reads the Faith table at every level.
- V: Errand_ReactionPose reads the reaction table at 3 x v10 + v9, each in 0..2 from the Faith and Brave bands (< 36 gives 0, < 66 gives 1, < 101 gives 2, else 0): reads 0..8.
- V: Errand_RollBonusLoot: treasure pair at pairs[2 c - 2] (gil tier) / [2 c - 1] (JP tier); roll triple at [6 c - 6 + 2 r] and the next, r = 0 (60 %), 1 (30 %), 2 (10 %) from a xorshift draw.
- V: Errand_ComputeRewards uses the day index (now day - days_base) only when it is >= 0, clamped to 9.

## Open questions

None recorded.
