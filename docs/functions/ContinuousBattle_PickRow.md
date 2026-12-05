# ContinuousBattle_PickRow

- **Address:** `0x14014F00C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousBattle_PickRow(UIAddonFFTOBattleContinuous *addon, ..., unsigned int eventId)`
- **Callers:** ContinuousBattle_Begin
- **Callees:** UIAddon_LoadByRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks the ContinuousSortieConfirm sub-row that applies and loads the screen layout for it.

## Behavior

- V: checks the EventId row again (word +0x10 = 289), then takes the first sub-row (key, n) of the ContinuousSortieConfirm table whose UserSituation (column user_situation, +0x04) holds.
- V: the entry is kept at addon +976 and UIAddon_LoadByRow(addon, 123) loads the layout; every later method of the screen reads the row through +976.

## State touched

- Calls: [UIAddon_LoadByRow](UIAddon_LoadByRow.md)
- Reads: [g_ContinuousSortieConfirmTable](../globals/g_ContinuousSortieConfirmTable.md)

## Referenced by

- Appears in flows: [ContinuousBattleConfirmScreen](../flows/ContinuousBattleConfirmScreen.md)
- Called by: [ContinuousBattle_Begin](ContinuousBattle_Begin.md)
- Observed behaviours: [ArrayColumnsAreReadFromRowStart](../behaviors/ArrayColumnsAreReadFromRowStart.md)

## Notes

Array columns of this row are read as the row start plus the column's offset dword, with the count in the next dword (0x14014F78B for button_texts).

## Open questions

None recorded.
