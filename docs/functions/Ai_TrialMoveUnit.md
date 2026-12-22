# Ai_TrialMoveUnit

- **Address:** `0x14038AA68`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Ai_TrialMoveUnit()`
- **Callers:** Battle_AITurnRun (before the action, or after it when byte_1418716B4 is not 0)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the AI's unit on the plan's tile inside a trial run.

## Behavior

- V: acts only when g_AiTargetTile (x, layer, y) is not the tile the turn started on (the dword at 0x1418724D0); the unit's record is not tested, and in the runs made by sub_140320C4C it already holds the plan's tile (seen live 2026-12-21).
- V: writes the tile into the unit's record +79 / +80 / +81 bit 7 and its moved byte +441 = 1.
- V: byte_14187235F is what stands on the tile (sub_140388E54: 1 a crystal, 2 a chest, 0 neither): on a crystal the unit's HP and MP are set to their maximum and bit 0x01 of +99 and +497 is cleared; on either, 2 is added to the plan's worth unless +99 has bit 0x01 or byte_141873062 is 17.

## Referenced by

- Called by: [Battle_AITurnRun](Battle_AITurnRun.md)

## Notes

Name is ours. The function has no unwind entry.

## Open questions

? byte_141873062.
