# Ai_ChooseModeAndTarget

- **Address:** `0x14031F794`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Ai_ChooseModeAndTarget(void)`
- **Callers:** Ai_UnitTurnStep
- **Callees:** Ai_NearestUnit, sub_140321704

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the AI mode of the acting unit (byte_141873062) and the unit it goes for (its target record) before the planner runs.

## Behavior

- V: a player unit on Auto-battle (side 0, +5 bit 0x08) takes its order from its record's +492 as the mode, and nothing else is chosen.
- V: a unit whose battle entry gives it a standing order (profile +4 bit 0x08) keeps that mode and target while the target is in play; else the bit is cleared and the choice below is made.
- V: a unit of a side other than 0: mode 16 when its profile +6 has bit 0x04 (Ai_SurveyTargets: most of its actions help) and +7 lacks 0x08; else mode 0 and the nearest unit of the other side as target (Ai_NearestUnit, kind 4).
- V: a unit of side 0: mode 0; at 44 / 128 of its HP or less (about a third) the target is the nearest crystal or unit of its side that gives HP (kind 5), above that the nearest unit of the other side (kind 4).
- V: the target goes into the profile: +5 the unit, +0 / +1 / +2 its tile (x, level, y), +4 bit 0x40 set and 0x20 cleared.
- V (seen live 2026-12-24): an AI guest at 12 of 76 HP (not in Critical) with nobody on its side that gives HP had itself as target; with one, that unit, and it walked toward it.

## State touched

- Calls: [Ai_NearestUnit](Ai_NearestUnit.md)

## Referenced by

- Observed behaviours: [HurtAiUnitsRetreat](../behaviors/HurtAiUnitsRetreat.md)

## Notes

Name is ours.

## Open questions

None recorded.
