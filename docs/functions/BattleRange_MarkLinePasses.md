# BattleRange_MarkLinePasses

- **Address:** `0x140281014`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleRange_MarkLinePasses(const void *action, char lines)`
- **Callers:** BattleRange_MarkArea
- **Callees:** BattleRange_MarkLine

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Cuts an area down to straight lines from the acting unit toward the action's tile: one line (lines 1) or three (lines 3).

## Behavior

- V: BattleRange_MarkArea calls it after the diamond and the height band: with 1 when the action record's byte 4 has 0x04, with 3 when it has 0x02 (both run when both bits are set).
- V: it compares the acting unit's tile (record +0x4F, +0x50) with the action's tile (words +0xC and +0x10 of the action block): when the target lies toward +x it marks the line toward +x (BattleRange_MarkLine 0), toward -x the line 2, toward +y the line 6, toward -y the line 4; a target off both axes gets two lines.
- V: with 3, each line marked along x adds the two lines along y from the unit's tile (6 and 4), and each line along y the two along x: the line ahead and the two to its sides.
- V: last, on every tile of both levels, byte 0 of the range mark is cleared where byte 1 is 0, and byte 1 is cleared where it was set: only the marked tiles on the lines stay in the area.
- V: it sets dword_1411A7024 to 1 first.
- I: the lines start on the unit's own tile, so it stays in the area unless byte 4's 0x01 takes it out (BattleRange_MarkArea does that before).

## State touched

- Calls: [BattleRange_MarkLine](BattleRange_MarkLine.md)

## Referenced by

- Called by: [BattleRange_MarkArea](BattleRange_MarkArea.md)
- Observed behaviours: [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md)

## Open questions

None recorded.
