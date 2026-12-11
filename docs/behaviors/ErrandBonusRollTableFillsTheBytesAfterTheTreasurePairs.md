# ErrandBonusRollTableFillsTheBytesAfterTheTreasurePairs

- **Kind:** observed behaviour
- **Scope:** engine (errand data block)
- **Area:** [Errands](../areas/errands.md)
- **Affects:** [ErrandBlob](../tables/ErrandBlob.md), [Errand_RollBonusLoot](../functions/Errand_RollBonusLoot.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The bonus roll table of the errand block has 3 tiers x 8 categories of 2 bytes (48 bytes), so the bytes 2640 to 2671 are part of it and not a gap between the tables.

## Behavior

- V: Errand_RollBonusLoot indexes the table of header entry 11 with 3 x (category - 1) + tier, two bytes per entry; with the treasure pair table (16 bytes at 2608) before it and the JP tier table (2672) after it the block is continuous from 2608 to 2704.
- V: header entries 7 and 14 (offsets 28 and 56) have no code reference; the 32 bytes at 2576 and the 24 bytes at 2744 are read by nothing.

## Open questions

None recorded.
