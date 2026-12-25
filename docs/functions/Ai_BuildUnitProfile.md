# Ai_BuildUnitProfile

- **Address:** `0x1403167E4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Ai_BuildUnitProfile(int unit)`
- **Callers:** BattleUnit_SetStatusVisual, sub_14020A7F0, sub_14020AD64, sub_14026A048, sub_14026A7B8, sub_1403166C0
- **Callees:** sub_140316B04, Action_BuildCurrentAction, AbilityAction_GetRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds one unit's AI profile (16 bytes in g_AiUnitProfiles): its standing order from the battle entry and three counts over its candidate actions.

## Behavior

- V: returns at once when the unit's record (g_PreviewUnitTable + 512 x unit) is empty (+1 = 0xFF) or its AI number (g_AiUnitNumber[unit]) is 16 or more.
- V: sub_140316B04 fills the unit's candidate actions; profile +9 = 0 and +10 = 0xFF; for each of the up to 34 actions in the unit's g_AiCommandTable row (end marker 0xFF) it builds the action (Action_BuildCurrentAction) and counts it.
- V: an action whose command-table flag byte lacks bit 0x08 adds to two counters by bits 0x01 and 0x02 of the built action, and when the built action's byte (third byte of dword_1418716B0) is not 0 it counts it and keeps its highest value in profile +9 and its lowest in +10.
- V: the action's flag byte then loses bits 0..2 and, unless the action is marked off (top byte bit 7 or 0x40), gets 0x04 or 0x02 by the built action's kind (the rules test bits 0x3C of the action word's top byte and the ability's action record bytes +4 and +6).
- V: profile +12 = 4 x (actions counted by bit 0x01) / all actions, +11 = 4 x (actions with the non-zero byte) / all actions, +13 = 4 x (actions counted by bit 0x02) / all actions; 0 when the unit has no action.
- V: profile +4..+8 = unit +409..+413 (the entry's bytes +35..+39); profile +0 = unit +407, +2 = unit +408, +1 = bit 7 of unit +409, +3 = 0.
- V: when profile +4 has bit 0x08: with profile +7 bit 0x04 the unit's AI mode byte (0x14187304D + unit, addressed as g_AiCurrentAction + 6573 + unit) becomes 17; else with bit 0x40 it looks for a unit on the field whose +401 (its entry's unit id) equals profile +5; none found clears bit 0x08; found: profile +5 = that unit's index, and with bit 0x10 unit +493 = that index and the AI mode = 12 when the two units' side bits (+494 & 0x30) differ, else 14.
- V: profile +12 / +13 = 4 x the share of the unit's actions with flags4 bit 8 (voiced) / bit 9 (hampered by Blindness); Battle_AITurnRun scales the AI value of Silence / Blindness on that unit with them.
- V: profile +9 / +10 = highest / lowest MP cost (g_AiCurrentAction +18) of the unit's actions; +11 = 4 x the share of actions with an MP cost.
- V: the command entry gets flag 0x04 for flags4 byte 2 & 0x3C (bits 18..21; full tile search, no self test) at 0x140316916, flag 0x02 for small or single-target actions (area 0, or action record +4 & 0x41), none for byte 2 bits 6 / 7.
- V (seen live 2026-12-06): it is not run at each turn: command sets written into a unit's battle record (+0x12, +0x13) during a battle did not reach that unit's row in the AI command table over many of its turns; a direct call of sub_140316B04(slot) rebuilt the row at once (it returns the row's entry count).
- V: it returns at once for a unit off the field. Its caller sub_1403166C0 first gives each battle record that is there its AI number (g_AiUnitNumber), in record order, then builds the profiles.

## State touched

- Calls: [sub_140316B04](sub_140316B04.md), [Action_BuildCurrentAction](Action_BuildCurrentAction.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [g_AiUnitNumber](../globals/g_AiUnitNumber.md), [g_AiCommandTable](../globals/g_AiCommandTable.md), [UnitWorkRecord.ai_order](../structs/UnitWorkRecord.md#ai_order), [UnitWorkRecord.unit_id](../structs/UnitWorkRecord.md#unit_id)
- Writes: [g_AiUnitProfiles](../globals/g_AiUnitProfiles.md), [UnitWorkRecord.ai_target](../structs/UnitWorkRecord.md#ai_target)

## Referenced by

- Called by: [BattleUnit_SetStatusVisual](BattleUnit_SetStatusVisual.md), [SceneUnit_RunRebuild](SceneUnit_RunRebuild.md), [sub_1403166C0](sub_1403166C0.md)
- Observed behaviours: [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md), [TheAiHandlesSixteenUnitsOnTheField](../behaviors/TheAiHandlesSixteenUnitsOnTheField.md)

## Notes

Replaces the older hand-written sheet sub_1403167E4, which called the profile a row of a shared text buffer. The profile bytes +0..+8 come from the 7-byte tail of the battle entry (BattleSpawnEntry +33..+39) that Unit_ApplySpawnRecord copies to unit +407..+413.

## Open questions

? the meaning of the AI modes 12, 14 and 17; ? what profile +0..+2 (I: a tile) and +6..+8 drive in the AI turn.
