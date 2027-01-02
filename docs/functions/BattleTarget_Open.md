# BattleTarget_Open

- **Address:** `0x140204F60`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleTarget_Open(void)`
- **Callers:** sub_14020A7F0, sub_14020AD64
- **Callees:** SceneObject_GetSelected, BattleMsg_Dispatch, sub_1401EB530, sub_1401FA79C, sub_14021060C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

An ability has been chosen that needs a target: the step that leads to the choice of a tile.

## Behavior

- V: sets g_BattleState to 22 and sends message kind 1 (BattleMsg_Dispatch) for the selected unit, with variant 1 when scene unit +400 is 3 (nothing in reach), else 0.
- V: then sub_1401FA79C for a unit the player commands, sub_14021060C for another.

## State touched

- Calls: [SceneObject_GetSelected](SceneObject_GetSelected.md), [BattleMsg_Dispatch](BattleMsg_Dispatch.md)

## Referenced by

- Called by: [sub_14020A7F0](sub_14020A7F0.md)

## Notes

Was sub_140204F60.

## Open questions

None recorded.
