# Ai_NearestUnit

- **Address:** `0x14038D8E8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_NearestUnit(int kind)`
- **Callers:** Ai_ChooseModeAndTarget, sub_14038BC00, sub_14038CA28, sub_14038D65C
- **Callees:** Ai_LeavesUnitOut, sub_14038E07C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the nearest unit of a kind for the acting unit, by steps in a straight count (|dx| + |dy|).

## Behavior

- V: units that Ai_LeavesUnitOut leaves out, and Stone, never count. With none found it returns the acting unit itself.
- V: kind 5 (where a badly hurt unit goes): any crystal (+0x61 & 0x40), or a unit of the acting unit's side (the acting unit included) that is not KO'd and whose profile +6 has bit 0x02.
- V: that bit is set by Ai_SurveyTargets for a unit one of whose usable actions gives HP to the side it helps (g_AiCurrentAction +13 & 0x80 with & 0x01); this is its only reader found.
- V: kind 4: a unit of the other side that g_AiPlanTargetUnits marks, without AI flag 0x20 and with byte 0x141872EDC bit 0x80, not under status 13 (+0x62 & 4).
- V: kind 1 leaves out an adjacent unit whose tile is 3 or more lower; kind 2 a unit of the other side; kind 0 anyone not KO'd and not under status 13.
- V: the first of equals (lowest slot) is kept.

## State touched

- Calls: [Ai_LeavesUnitOut](Ai_LeavesUnitOut.md)

## Referenced by

- Called by: [Ai_ChooseModeAndTarget](Ai_ChooseModeAndTarget.md)
- Observed behaviours: [AiLeavesOutHiddenUnits](../behaviors/AiLeavesOutHiddenUnits.md), [HurtAiUnitsRetreat](../behaviors/HurtAiUnitsRetreat.md)

## Notes

Name is ours.

## Open questions

None recorded.
