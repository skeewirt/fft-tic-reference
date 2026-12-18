# Ai_PlanByMode

- **Address:** `0x14038C95C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_PlanByMode(void)`
- **Callers:** Ai_PlanStart
- **Callees:** sub_14038CA28, sub_14038CEC4, sub_14038D65C, sub_140320E18, sub_14038D40C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks the plan step by the AI mode of the acting unit.

## Behavior

- V: by byte_141873062: 12 sub_14038CA28; 14 sub_14038CEC4 (on -2 then sub_14038D65C); 16 sub_140320E18 with the target record set to the unit in the acting unit's +493, unless sub_14038D40C answers, then mode 14; 17 sub_14038D65C; any other mode plans nothing (0).
- V: for a player unit on Auto-battle the mode is its record's +492 (record AutoBattleOrdersAreAiModes).
- V: returns 1 when a step planned, -1 when it stopped to go on later.

## State touched

- Calls: [sub_14038CA28](sub_14038CA28.md), [sub_14038CEC4](sub_14038CEC4.md), [sub_14038D65C](sub_14038D65C.md), [sub_140320E18](sub_140320E18.md)

## Referenced by

- Called by: [Ai_PlanStart](Ai_PlanStart.md)
- Observed behaviours: [AutoBattleOrdersAreAiModes](../behaviors/AutoBattleOrdersAreAiModes.md)

## Open questions

None recorded.
