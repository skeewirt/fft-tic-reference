# Ai_SurveyTargets

- **Address:** `0x14031FD40`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Ai_SurveyTargets(int flag)`
- **Callers:** Ai_UnitTurnStep
- **Callees:** Action_BuildCurrentAction, Ai_ActionWorthOnUnit, Ai_StatusLastsTurns, Item_GetRecord, sub_140321704, sub_14038E2AC, Unit_IsSetAbilityLearned, sub_140320490

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Before planning, goes over every unit and every action in the acting unit's action list and notes what those actions could do to each unit (hurt it, help it), then marks which of its own actions are worth planning with.

## Behavior

- V: for each of the 21 units and each of the 34 entries of its row in g_AiCommandTable (ended by 0xFF) it fills g_AiCurrentAction with Action_BuildCurrentAction and skips actions the unit cannot use (statuses 37 Disable, 33 Atheist, the ability gates, items not held: g_InventoryCounts).
- V: it counts the actions whose flag byte (g_AiCurrentAction +13) has bit 0x02 (they hurt) and bit 0x01 (they help), and from them sets bits 0x01 / 0x02 / 0x04 of the unit's AI byte (byte_141872EDE + 16 x slot).
- V: then for the acting unit's own list it drops some entries when nothing needs them (sub_140320490 with 27, 26, 38, 17) and, for each remaining one, asks Ai_ActionWorthOnUnit whether it is worth trying on the acting unit itself (entry flag bit 0x01).
- V: it keeps the shortest reach of a hurting action and of a helping one (+14 / +15 of the record at qword_1418724D8).
- V: for a command of kind 2 (Throw) it walks ability ids 383..392 (Unit_IsSetAbilityLearned for availability), then item ids 0..255 (Item_GetRecord), keeping the item whose record byte +5 matches the throw category; the pick goes to word_1418724B4 / byte_1418724B6.
- V: the slot test at 0x14032003F (v5 != 255) is a battle-unit sentinel, not an item id.
- V: r8 = 0x25 before the call to Ai_StatusLastsTurns at 0x14031FE7E, which never writes it, so lea r10d, [r8 - 0x24] = 1 and the register is set to 1 again at 0x14032029C: the tests on +15, +13 and the or into the survey byte use bit 0.
- V: second loop: the share of the acting unit's usable actions with flags4 bit 11 goes to g_AiChanceGatedShare; actions with flags4 bit 5 OR their status sets into g_AiRemovableStatuses; flags4 bit 6 without bit 1 sets g_AiHasMpRestorer.
- V: four Ai_DropUnneededStatusAction calls: Shell (27), Protect (26), Reflect (38), Float (17) when the enemies' hurting actions with flags4 bit 17, bit 16, bit 14 or element Earth are at most one eighth of all their hurting actions (Float: none).
- V: helping actions (flags4 bit 0) are counted per unit: profile +6 bit 2 when they are more than 76/128 of the unit's actions (0x1403203AE); the shortest reach of a helping / hurting action goes to the acting profile +15 / +14 (halved for command kind 1); with bit 7 (hp) profile +6 bit 1 (0x140320338). No reader of profile +6 bits 1 and 2 was found.
- V: the MP test is at 0x14031FEC5: the current action's cost byte (dword_1418716B0 + 2) against the unit's MP word (r15 - 0x2E, r15 = the unit + 0x62); above it, the entry is skipped. An entry that passes every test gets bit 0x80 of its flag byte +3 (the 'usable this turn' mark); the planners (Ai_PlanActionTargets) skip entries without it.

## State touched

- Calls: [Action_BuildCurrentAction](Action_BuildCurrentAction.md), [Ai_ActionWorthOnUnit](Ai_ActionWorthOnUnit.md), [Ai_StatusLastsTurns](Ai_StatusLastsTurns.md), [Item_GetRecord](Item_GetRecord.md), [Unit_IsSetAbilityLearned](Unit_IsSetAbilityLearned.md), [Ai_DropUnneededStatusAction](Ai_DropUnneededStatusAction.md)
- Writes: [g_AiChanceGatedShare](../globals/g_AiChanceGatedShare.md), [g_AiRemovableStatuses](../globals/g_AiRemovableStatuses.md), [g_AiHasMpRestorer](../globals/g_AiHasMpRestorer.md)

## Referenced by

- Called by: [Ai_UnitTurnStep](Ai_UnitTurnStep.md)
- Observed behaviours: [AiDefensiveBuffNeed](../behaviors/AiDefensiveBuffNeed.md), [AiJudgesStatusesThroughTheFortyBitSetsAndAValueTable](../behaviors/AiJudgesStatusesThroughTheFortyBitSetsAndAValueTable.md), [TheAiHandlesSixteenUnitsOnTheField](../behaviors/TheAiHandlesSixteenUnitsOnTheField.md), [TheByteFFhStandsForNoUnit](../behaviors/TheByteFFhStandsForNoUnit.md)
- Reads tables: [AbilityKind2_ThrowCategory](../tables/AbilityKind2_ThrowCategory.md)
- Resolves registries: [AbilityAuxFlags4Bits](../registries/AbilityAuxFlags4Bits.md)

## Notes

Name is ours.

## Open questions

? the exact meaning of each AI byte bit and of the ratio test (count x 128 / total, threshold 76).
