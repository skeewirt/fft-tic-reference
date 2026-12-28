# Ai_BuildReachRows

- **Address:** `0x14031F92C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_BuildReachRows(int stay)`
- **Callers:** not recorded
- **Callees:** Battle_MoveRange_Build

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the tiles the acting unit could stand on this turn and keeps them for the AI as one bit a tile.

## Behavior

- V: Battle_MoveRange_Build marks the tiles; each marked one (byte 5 of its record, bit 0x20) sets bit 0x8000 >> x of the word g_AiReachRows[0][level][y]. Tiles other units stand on are taken out, the unit's own put in.
- V: with the argument not 0, or the unit unable to move, only its own tile is set.
- V: a set has 18 words a level, and the rows are written for every y below the map's depth: on a map deeper than 18 tiles the rows from 18 on fall into the next level's words. A column from 16 on has no bit, 0x8000 >> x being 0.
- V: 72 more bytes (0x1418722C4) are made the same way from the tiles that are not closed and that have a surface.
- V (2026-12-27): a tile with another unit on it is always taken out, a possible mount too, so the AI never boards one. A unit that already rides moves by its mount's record (Battle_MoveRange_Build, +0x1B4 & 0x1F).

## State touched

- Calls: [Battle_MoveRange_Build](Battle_MoveRange_Build.md)

## Referenced by

- Observed behaviours: [AiSeesSixteenColumnsAndEighteenRows](../behaviors/AiSeesSixteenColumnsAndEighteenRows.md), [BattleUnitMountLinkByte](../behaviors/BattleUnitMountLinkByte.md)

## Notes

I: the second and third set of g_AiReachRows are the tiles left over after Ai_PlanApproach has weighed the first.

## Open questions

None recorded.
