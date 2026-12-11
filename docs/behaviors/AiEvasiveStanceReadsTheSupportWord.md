# AiEvasiveStanceReadsTheSupportWord

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_140320E18](../functions/sub_140320E18.md), [sub_14038CA28](../functions/sub_14038CA28.md), [sub_14038CEC4](../functions/sub_14038CEC4.md), [sub_14038D65C](../functions/sub_14038D65C.md), [Ai_UnitTurnStep](../functions/Ai_UnitTurnStep.md), [Unit_ListBattleCommands](../functions/Unit_ListBattleCommands.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The AI planner decides whether a unit may end its turn in Evasive Stance from the unit's equipped support word (+0x16 equal to 479), not from the passive bit the battle menu uses. Four planner steps write that answer into the same byte.

## Behavior

- V: sub_140320E18, sub_14038CA28, sub_14038CEC4 and sub_14038D65C each end a kept plan by writing byte_141872EB1 = 2 when the AI unit's (qword_141872EA0) word +0x16 is 479, else 0.
- V: Ai_UnitTurnStep, inside its final test, answers kind 2 when the unit's +442 is set or byte_141872EB1 is 0, else kind 1 with the words from 0x141872EB0 copied to its result.
- V: the battle menu lists Evasive Stance from the bit +0x9B 0x40 (Unit_ListBattleCommands), which the build sets from the same equipped word.
- I: 2 is the Evasive Stance command (set 2 of the command list), so an AI unit or an Auto-battle unit ends a turn in Evasive Stance only when Evasive Stance is its equipped support word; a unit whose bit is set some other way has the menu row but the AI does not use it.

## Open questions

? the reader of the kind-1 result (which turns 2 into the Evasive Stance action); not yet seen live.
