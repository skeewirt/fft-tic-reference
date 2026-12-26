# BattleVoice_BindUnits

- **Address:** `0x1401EA4D8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleVoice_BindUnits(void *battleControl)`
- **Callers:** sub_1401F014C, sub_140210AF0
- **Callees:** BattleVoice_AssignPatterns

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives each of the 21 voice holders of the battle controller its unit.

## Behavior

- V: for the records 0..20: BattleVoice_AssignPatterns(battle controller + 0xA83D8 + 136 x slot, the unit's record), whether the record is in use or not.

## State touched

- Calls: [BattleVoice_AssignPatterns](BattleVoice_AssignPatterns.md)
- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md)

## Notes

Source: exe code read 2026-12-26. 81 bytes, read whole.

## Open questions

None recorded.
