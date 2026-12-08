# g_BattleTurnResult

- **Kind:** global
- **Address:** `0x140D3A868`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `u32`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle turn engine's result word for the unit whose turn it is. BattleTurn_EventCheck picks the mode of the battle's event check from it: 256 or 65280 = mode 0 (the trigger rows run), 512 or 768 = a probe then mode 0 or 1; the battle frame update probes only while it is 512.

## Behavior

- V: BattleTurn_EventCheck: 256 / 65280 -> BattleMsg_Dispatch(8, 0, ...); 512 / 768 -> the probe (mode 2) first; any other value -> mode 1.
- V: Battle_CommandTask builds its empty request when it is 256 (the turn's start).
- V (seen live 2026-12-08): 256 at a unit's turn start and still 256 at the check after its move: it does not tell a turn's start from a later check of the same turn.

## Referenced by

- Read by: [BattleTurn_EventCheck](../functions/BattleTurn_EventCheck.md)

## Open questions

? what 65280 and 768 stand for; ? its writers.
