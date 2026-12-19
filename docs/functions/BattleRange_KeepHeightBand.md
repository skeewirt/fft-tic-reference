# BattleRange_KeepHeightBand

- **Address:** `0x14027EA18`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long BattleRange_KeepHeightBand(uint8 centre_height, uint8 vertical, int upper_only)`
- **Callers:** BattleRange_MarkArea
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Keeps, on each map column, the level of the area nearest the centre's height, and drops it when it is further from it than the ability's vertical reach.

## Behavior

- V: for each of the 256 columns it reads both levels' heights in half steps ((byte 3 & 0x1F) + 2 x (byte 2 + (byte 3 >> 5)) of the tile record); a tile with byte 6 bit 0x01 counts as no tile (its mark is cleared and its height is -255).
- V: with upper_only (the action record's byte 4 bit 0x20) the lower of the two levels is dropped from the comparison.
- V: the mark of the level further from the centre is cleared; the nearer one is cleared too when it is more than 2 x vertical half steps away.
- V: BattleRange_MarkArea passes the centre tile's height, byte 2 of the action record (exe.ability.action_vertical) and byte 4 bit 0x20.

## Referenced by

- Called by: [BattleRange_MarkArea](BattleRange_MarkArea.md)
- Observed behaviours: [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md)

## Open questions

None recorded.
