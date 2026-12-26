# SomeUnitNumbersShareTheirByteWithFlags

- **Kind:** observed behaviour
- **Scope:** engine (battle unit slot index)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_SetTile](../functions/Unit_SetTile.md), [Battle_MoveRange_InitTiles](../functions/Battle_MoveRange_InitTiles.md), [Battle_MovePath_Build](../functions/Battle_MovePath_Build.md), [BattleUnit_BuildCursorRecord](../functions/BattleUnit_BuildCursorRecord.md), [Action_BuildCurrentAction](../functions/Action_BuildCurrentAction.md), [Unit_GetReachHeight](../functions/Unit_GetReachHeight.md), [Ai_LeavesUnitOut](../functions/Ai_LeavesUnitOut.md), [g_MoveBlockers](../globals/g_MoveBlockers.md), [g_TurnList](../globals/g_TurnList.md), [g_ExtraPageOwner](../globals/g_ExtraPageOwner.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Where a battle slot is kept together with flags it has 5 or 6 bits, and one value of it often means 'none'. The places found are the turn order list, the mount link, the move blockers, the cursor record, a path's last byte, the AI's command word and the owner of an extra sprite page.

## Behavior

- V: 5 bits: g_TurnList entries (31 is the end), the mount link +0x1B4 (0x80 rides, 0x40 is ridden), the entries of g_MoveBlockers, the cursor record's byte +3, the owner of an extra page (a drawing slot).
- V: 6 bits: the unit in an AI command word (bits 10 to 15), read with sign. 7 bits: the mount at the end of a path.
- V: 'none': 0xFF as a battle slot, 0x7F for the unit whose move range is built (0x14188260D), 255 and 254 for a page's owner. Read with 5 bits, a free page looks like slot 31's and one kept for an event like slot 30's.
- V: a search over every function that reads the slot byte +0x1BC, or multiplies a number by the record's size, found no other place that puts flags beside a unit's number.

## Notes

See also SlotIndexCarriersAreBytesAndFiveBits.

## Open questions

None recorded.
