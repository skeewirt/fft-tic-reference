# BattleAction_AwardAndClear

- **Address:** `0x140206050`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleAction_AwardAndClear(void)`
- **Callers:** BattleAction_Kickoff
- **Callees:** sub_1402607C0, SceneObject_FindBySlot, sub_140204E84, Battle_AwardUnitJp, sub_14026880C, sub_1401FA7D4, sub_140205F28

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The end of an action and of the reactions after it: gives the selected unit the action's EXP and JP, keeps what it got for the display and clears the action's busy marks.

## Behavior

- V: runs sub_140204E84 on the scene objects of the slots 0..15 that exist, then works on the selected scene unit (sub_1402607C0).
- V: calls Battle_AwardUnitJp(slot, scene +462) with the slot byte +444 of the scene unit's record (scene +328): the four bytes there are the EXP, the JP, the new level and the new job level of the award.
- V: when that answers -1 (the unit may not earn) the bytes +462, +463 and +464..+465 are cleared.
- V: then sub_14026880C and sub_1401FA7D4 on the scene unit, sub_140205F28, and dword_142FCE7CC, dword_140D3A844 and g_ActionEffectBusy set to 0.
- V: the award goes to the selected unit, also when reactions of other units followed its action.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [Battle_AwardUnitJp](Battle_AwardUnitJp.md)

## Notes

Whole function read.

## Open questions

None recorded.
