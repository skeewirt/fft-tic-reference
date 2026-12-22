# g_BattleTurnSlot

- **Kind:** global
- **Address:** `0x1407B0708`
- **Type:** `battle`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

int32: the slot of the unit whose turn it is, -1 before the first turn of a battle; written by Battle_TurnEngine when a turn begins. It keeps the unit until the next turn begins, while the record's own mark (+0x1B8) is cleared as the unit is done, before its facing is chosen (seen live 2026-12-21)

## Open questions

None recorded.
