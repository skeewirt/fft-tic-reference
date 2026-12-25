# Battle_AITurnPrepare

- **Address:** `0x14031F534`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 __fastcall Battle_AITurnPrepare()`
- **Callers:** `sub_14031F130` (`0x14031F262`, the AI turn task)
- **Callees:** `Ai_LeavesUnitOut`, `Battle_AITurnRun` (`0x14038A468`)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the per-unit AI table (visibility, HP/MP ratios, flags) and then runs one AI turn.

## Behavior

- V: for all 21 units: `Ai_LeavesUnitOut(i)` marks the unit in the AI table at `v1`; units not visible get flag `0x10`.
- V: sets per-unit flags: `v1[1] = 1` for units other than the acting one, `0x20`/`0x40` from `unit[2] & 0x20`,
  `0x01`/`0x02` from HP and MP below half, `0x80` when HP is below 3/4 of max; the low bits of `v1[0]` are cleared
  first.
- V: sets `byte_141872357 |= 1`, `byte_1418716B4 = 1`, `byte_1418716BD = 0` and calls `Battle_AITurnRun`.
- V: returns `-1` when the AI driver aborts (engine state restored), else 0, and clears `byte_141872357` bit 0.
- V (2026-12-20): the per-unit record is 16 bytes from `0x141872EDE` (`v1` = record + 1, the flag byte); the unit
  pointer `v2` is the unit record + 0x61 (its status bytes), so the HP tests read +0x30 / +0x32 and the MP tests +0x34 /
  +0x36. A KO'd unit (+0x61 & 0x20) gets flag `0x20`, or `0x40` instead when it also has Reraise (+0x63 & 0x20).
- V: `sub_140321704(slot)` is true for a unit whose flag byte has `0x10` or `0x20`, or whose +0x62 has bit 0x80 (Stone);
  `Ai_SurveyTargets` skips such a unit before it builds any action against it (0x14031FDB9), as do `Ai_PlanStart`,
  `sub_14031F68C`, `sub_14031F794`, `sub_14038BC00` and `sub_14038CA28`. So a KO'd unit without Reraise is never a target
  in the survey, whatever the action's AI flags say.
- V (seen live 2026-12-20): an enemy-controlled unit whose only spell revives a KO'd unit and makes it a Traitor (AI flags:
  hurts the other side, adds statuses), with a KO'd unit of the other side beside it, never cast it over four rounds and
  attacked a living unit instead; with the same spell allowed on living units it cast it on a living unit of the other
  side. The per-unit flag byte of the KO'd unit read `0xA1`.
- V (2026-12-21): the units each AI action is aimed against are copied at the start of every action from the list
  `Ai_BuildKeptUnits` builds (`Ai_PlanActionTargets`, 0x1403884B7). That list keeps only units whose byte at
  `0x141872EDC` + 16 x slot has bit 0x80, which `Battle_AITurnRun`'s first pass never sets on a KO'd unit without
  Reraise; so even a unit `Ai_PlanStart` marked is no target of any action while it is KO'd.

## State touched

- Calls: [Ai_LeavesUnitOut](Ai_LeavesUnitOut.md), [Battle_AITurnRun](Battle_AITurnRun.md)

## Referenced by

- Called by: [Ai_UnitTurnStep](Ai_UnitTurnStep.md)
- Observed behaviours: [AiLeavesOutHiddenUnits](../behaviors/AiLeavesOutHiddenUnits.md)

## Notes

The AI table byte layout (`v1[0..4]`) is a scoring input for `Battle_AITurnRun`; it is rebuilt every AI turn.

## Open questions

The meaning of the per-unit bytes `v1[1..4]` used by the scoring code. How the AI revives its own KO'd allies when the
survey skips them (a separate path; `sub_14038CEC4` tests flags `0x10` and `0x40`).
