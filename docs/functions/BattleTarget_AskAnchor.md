# BattleTarget_AskAnchor

- **Address:** `0x1402072F8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleTarget_AskAnchor(void)`
- **Callers:** Battle_StateConfirmAction
- **Callees:** SceneObject_GetSelected, Battle_FindUnitNodeAt, BattleMsg_Dispatch, Guide_TryAutoShow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After the forecast is accepted: asks whether the unit or the tile is meant, where that makes a difference.

## Behavior

- V: sets g_BattleState to 27 and sends message kind 4 (BattleMsg_Dispatch) with the variant 0 to 4 by +400 and by whether a unit stands on the tile.

## State touched

- Calls: [SceneObject_GetSelected](SceneObject_GetSelected.md), [Battle_FindUnitNodeAt](Battle_FindUnitNodeAt.md), [BattleMsg_Dispatch](BattleMsg_Dispatch.md), [Guide_TryAutoShow](Guide_TryAutoShow.md)

## Notes

Was sub_1402072F8.

## Open questions

None recorded.
