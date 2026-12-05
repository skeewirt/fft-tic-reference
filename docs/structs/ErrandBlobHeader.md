# ErrandBlobHeader

- **Kind:** structure
- **Area:** [Errands](../areas/errands.md)
- **Size:** 60 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The fifteen byte offsets at the start of the errand data block; the readers add them to the block address at run time, one per sub-table.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="records"></a>`0x0` | records | `uint32` | V | Offset of the errand records (23 bytes each, 96 of them): read by Errand_LoadRecord. |
| <a id="money"></a>`0x4` | money | `uint32` | V | Offset of the fee money table (16-bit values): Errand_LoadRecord. |
| <a id="reaction"></a>`0x8` | reaction | `uint32` | V | Offset of the reaction pose table: Errand_ReactionPose. |
| <a id="jobfit_category"></a>`0xC` | jobfit_category | `uint32` | V | Offset of the job fit by errand category (8 rows of 22): Errand_ScoreParty. |
| <a id="jobfit_type"></a>`0x10` | jobfit_type | `uint32` | V | Offset of the job fit by errand type (3 rows of 22): Errand_ScoreParty. |
| <a id="brave"></a>`0x14` | brave | `uint32` | V | Offset of the Brave scores (5 per type); the same table also serves as the level score table: Errand_ScoreParty. |
| <a id="faith"></a>`0x18` | faith | `uint32` | V | Offset of the Faith scores (5 per type): Errand_ScoreParty. |
| <a id="level_table"></a>`0x1C` | level_table | `uint32` | V | Offset of a rising level table: read by no code. |
| <a id="jp_tiers"></a>`0x20` | jp_tiers | `uint32` | V | Offset of the JP tiers: Errand_ComputeRewards, Errand_RollBonusLoot. |
| <a id="gil_tiers"></a>`0x24` | gil_tiers | `uint32` | V | Offset of the gil tiers: Errand_ComputeRewards, Errand_RollBonusLoot. |
| <a id="treasure_pairs"></a>`0x28` | treasure_pairs | `uint32` | V | Offset of the treasure pairs: Errand_RollBonusLoot. |
| <a id="roll_triples"></a>`0x2C` | roll_triples | `uint32` | V | Offset of the roll triples: Errand_RollBonusLoot. |
| <a id="jp_day_percent"></a>`0x30` | jp_day_percent | `uint32` | V | Offset of the JP day percentages: Errand_ComputeRewards. |
| <a id="gil_day_percent"></a>`0x34` | gil_day_percent | `uint32` | V | Offset of the gil day percentages: Errand_ComputeRewards. |
| <a id="tail_list"></a>`0x38` | tail_list | `uint32` | V | Offset of a 24-byte list at the end of the block: read by no code. |

## Behavior

- V: no code operand lands inside the block past the header (every access is block base + header entry + index) and no data pointer points into it.
- V: the stock offsets are 60, 2268, 2288, 2300, 2476, 2544, 2560, 2576, 2672, 2688, 2608, 2624, 2704, 2724, 2744 (block size 2768).

## Referenced by

- Observed behaviours: [ErrandBlobReaders](../behaviors/ErrandBlobReaders.md)

## Notes

Entries 7 and 14 may be changed without any effect.

## Open questions

None recorded.
