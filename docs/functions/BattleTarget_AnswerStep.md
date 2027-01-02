# BattleTarget_AnswerStep

- **Address:** `0x14020C5C0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleTarget_AnswerStep(void)`
- **Callers:** sub_140210AF0
- **Callees:** SceneObject_GetSelected, Battle_FindUnitNodeAt, BattleRange_MarkRing, BattleTarget_Begin, BattleAct_SetChargeMotion

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The frame step of the question whether the unit or the tile is meant (g_BattleState 27, asked by BattleTarget_AskAnchor): writes what the action is aimed at.

## Behavior

- V: for the player's unit: 5 = the tile; 6 and 7 = the unit on the tile, its slot at scene unit +387; the kind goes to +386, the cursor's tile to +388, +390, +392. 8 goes back to the aim.
- V: for another unit a target of kind 5 under an area of kind 2 becomes the unit itself (6).
- V: then BattleAct_SetChargeMotion.

## State touched

- Calls: [SceneObject_GetSelected](SceneObject_GetSelected.md), [Battle_FindUnitNodeAt](Battle_FindUnitNodeAt.md), [BattleRange_MarkRing](BattleRange_MarkRing.md), [BattleTarget_Begin](BattleTarget_Begin.md)

## Notes

Was sub_14020C5C0.

## Open questions

None recorded.
