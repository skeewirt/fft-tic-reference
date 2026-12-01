# MountsAreTheChocoboJobRange

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_MoveRangeSetup](../functions/Battle_MoveRangeSetup.md), [Battle_IsTileOccupied](../functions/Battle_IsTileOccupied.md), [BattleUnit_BuildCursorRecord](../functions/BattleUnit_BuildCursorRecord.md), [Unit_HasStatusGroup](../functions/Unit_HasStatusGroup.md), [g_StatusGroupMasks](../globals/g_StatusGroupMasks.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit may be ridden when its job is 94, 95 or 96 (the Chocobos) and it has no status of group 10. The game decides it from the job byte alone, in four places, each as sub al, 5Eh then a compare with 2.

## Behavior

- V (code read): Battle_MoveRangeSetup tests the acting unit (0x14027B07F: its range scratch byte +0x15) and every other unit (0x14027B18F: no bit 0x20 in its blocker id); Battle_IsTileOccupied skips such a unit (0x140282B5D); BattleUnit_BuildCursorRecord leaves bit 0x20 clear for it (0x1402812B7, no status test there).
- V (code read): an exhaustive scan of the code for 0x5E..0x60 found no other job range test of this kind.
- V (code read): status group 10 is Crystal, KO, Stone, Vampire, Chest, Berserk, Chicken, Toad and Charmed; Status_BuildFlagMasks writes it with three immediates (0x140274E9B, 0x140274EA4, 0x140274EAB), not from the status table.
- V (seen live 2026-11-30, a random battle at Zeklaus Desert, the acting unit a Knight-based class): with this job test widened for a test to also answer yes for Squire, Chemist, Knight and Archer, the move range lit the tiles of the four allies of those jobs as tiles to stop on; on the same turn with the stock test those tiles stayed dark.

## Open questions

None recorded.
