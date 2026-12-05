# BattleMenuCursorDefaultsReading

- **Kind:** observed behaviour
- **Scope:** engine (menu cursor defaults table, 31 x 16 bytes)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleCommand_StoreCursorRow](../functions/BattleCommand_StoreCursorRow.md), [g_BattleMenuCursorMemory](../globals/g_BattleMenuCursorMemory.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which parts of the menu cursor defaults table the game reads: only the first word of the first 12 rows.

## Behavior

- V: BattleCommand_StoreCursorRow is the only reader: it compares the current menu number with the u16 at +0 of each of the first 12 rows; on a match it copies a byte of the menu node into the per-unit memory.
- V: bytes +2..+7, the pointer at +8 and rows 12..30 are read by nothing; no data pointer reaches the table.
- V: the stored byte goes to 17 x unit with no menu offset, so each unit remembers one cursor row whatever the menu.

## Open questions

None recorded.
