# BattleMenu_PageOfUnit

- **Address:** `0x14030DC34`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleMenu_PageOfUnit(BYTE *unit)`
- **Callers:** Battle_MenuIdOfUnit
- **Callees:** Unit_GetActionGateState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks the page of the command menu from whose turn it is and what the unit has done.

## Behavior

- V: when a unit with the turn (+0x1B8) exists and it is not player-controlled (+0x05 & 8 clear), or its +0x1EC is neither 0 nor 10: 17 when the argument unit is player-controlled, else 18.
- V: moved = +0x65 & 8, or (the byte at +0x1BC, plus 1, is not 0xFF and +0x1B9 & 3 is 3). acted = +0x1BA or Unit_GetActionGateState's answer.
- V: a unit without the turn (+0x1B8 = 0): 15 when player-controlled, else 16.
- V: with the turn: moved gives 20 when acted, else 14; not moved gives 19 when acted, else 0.

## State touched

- Calls: [Unit_GetActionGateState](Unit_GetActionGateState.md)

## Referenced by

- Called by: [Battle_MenuIdOfUnit](Battle_MenuIdOfUnit.md)

## Notes

Was sub_14030DC34.

## Open questions

None recorded.
