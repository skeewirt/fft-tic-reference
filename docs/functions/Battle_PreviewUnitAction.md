# Battle_PreviewUnitAction

- **Address:** `0x140282BDC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Battle_PreviewUnitAction(int unit_slot)`
- **Callers:** sub_140206344
- **Callees:** BattleAct_CheckUseAndPayMp, AbilityAction_GetRecord, sub_140280170, sub_140282754, sub_140278E68, Unit_HasStatusGroup, memcpy, BattleAction_BuildUnitRequest, BattlePreview_BuildAction, sub_14041FAE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the reaction that strikes before the action a unit holds (First Strike and its like): the target's answer is built as a request of its own and resolved ahead of the action.

## Behavior

- V: the argument is a unit slot; the unit record is the 0x200-byte entry at 0x141853CE0 plus slot times 0x200.
- V: a unit marker of 0xFF at +1 returns at once.
- V: it saves the unit's MP (the word at +0x34), calls BattleAct_CheckUseAndPayMp for the action mode, and restores the word afterwards.
- V: it clears the per-unit words at +0x1CE and the byte at +0x1BB for all 21 slots before rebuilding.
- V: the command kind is taken from unit +0x1A1 and the ability id from +0x1A2; ids below 0x170 go through the ability record path.
- V: sub_140282754 builds the target list, sub_140280170 supplies the item range, and Unit_HasStatusGroup filters targets.
- V: BattleAction_BuildUnitRequest and BattlePreview_BuildAction are called to commit the rebuilt action and its preview.
- V: the tile mask is refreshed through 0x14041FAE0 at the end.
- I: this is the refresh the battle message system runs when the active unit changes, because its only caller is the battle notification function.
- V (2026-12-27): the word saved and restored at +0x34 is the unit's MP: the check of the action must not spend it here.
- V (2026-12-27): for First Strike the target needs bit 1 of +0x97 and a Brave roll (ability 358 is excluded); it then builds the counter's request, sets g_BattleActorSlot, g_BattleActionWord = 453 and dword_14186AFF8 = 1.
- V (2026-12-26): it goes on only when the target list holds exactly one unit, and works with that one.

## State touched

- Calls: [BattleAct_CheckUseAndPayMp](BattleAct_CheckUseAndPayMp.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [sub_140280170](sub_140280170.md), [Unit_HasStatusGroup](Unit_HasStatusGroup.md), [BattleAction_BuildUnitRequest](BattleAction_BuildUnitRequest.md), [BattlePreview_BuildAction](BattlePreview_BuildAction.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)
- Writes: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Notes

Whole function read (604 bytes). The single caller is the battle notification path, the name is older than the reading above.

## Open questions

None recorded.
