# MoveCodeKeepsTileNumbersInSixteenBits

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [g_BattleTileTable](../globals/g_BattleTileTable.md), [g_BattleRangeMarks](../globals/g_BattleRangeMarks.md), [g_MoveTileFlags](../globals/g_MoveTileFlags.md), [Battle_MoveRange_Build](../functions/Battle_MoveRange_Build.md), [Battle_MoveRange_CheckStep](../functions/Battle_MoveRange_CheckStep.md), [Battle_MoveRange_CheckSource](../functions/Battle_MoveRange_CheckSource.md), [Battle_MoveRange_InitTiles](../functions/Battle_MoveRange_InitTiles.md), [Battle_MovePath_Build](../functions/Battle_MovePath_Build.md), [Battle_MovePath_Write](../functions/Battle_MovePath_Write.md), [Battle_MovePath_CheckFrom](../functions/Battle_MovePath_CheckFrom.md), [BattleRange_MarkArea](../functions/BattleRange_MarkArea.md), [BattleRange_ClearWithin2](../functions/BattleRange_ClearWithin2.md), [BattleRange_SpreadDiamond](../functions/BattleRange_SpreadDiamond.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The range and move builders count a level as 256 tiles the same three ways as the rest of the game, and the move range and path code keeps its tile numbers in signed 16-bit values: two levels can hold at most 32,767 tiles there.

## Behavior

- V: the level's 256 enters as a shift by 8 (25 places in 17 of the builders; one shift right reads it back in Battle_MovePath_Write), as a multiplier 0x100 held in a register (imul, often in 16 bits: Battle_MoveRange_Build, Battle_MoveRange_CheckStep, Battle_MovePath_Build, Battle_MovePath_Write, Battle_MovePath_CheckFrom), as + 0x800 / + 0x500 on a pointer into the tile table / range marks, and as a displacement off a register holding the table's address in either direction (+0x500, -0x7FD).
- V: tile numbers are added and sign-extended in 16-bit registers (add dx, cx; movsx r15, dx) in Battle_MoveRange_Build, Battle_MoveRange_CheckStep, Battle_MovePath_Build, Battle_MovePath_Write, Battle_MovePath_CheckFrom and sub_14027E5D4; sub_140280850 reads one from a 16-bit stack word.
- V: the units' own range marks follow the tiles' as entries 0x200 + unit (Battle_MoveRange_CheckSource, Battle_MovePath_Build, Battle_MovePath_CheckFrom; byte + 0xA03 off the marks' address); Battle_MoveRange_InitTiles walks all 0x210 entries.
- V: the path code marks 'no tile' as 0x200 (word_1418827DC), one past the last tile.
- V: sub_14027EA18 walks the upper level with a byte offset from 0x800 to 0x1000 and reads the lower level as offset - 0x7FA; sub_14027F974 starts a row 31 tiles to the left of a tile of the upper level (range marks + 0x466) and reaches the lower level with - 0x501 / - 0x500.
- V: BattleRange_MarkArea marks a tile of the lower level (below 0x100) again at tile + 0x100.

## Open questions

None recorded.
