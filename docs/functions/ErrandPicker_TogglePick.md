# ErrandPicker_TogglePick

- **Address:** `0x1401A2C80`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `int ErrandPicker_TogglePick(void *page, int index, int *mode, int *slotOut)`
- **Callers:** TavernMenu_OnCommand
- **Callees:** Announce_RaiseWithBattleArgs, sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks or unpicks a unit on the errand's unit picker (at most 3).

## Behavior

- V: the picked ids are three dwords at page +2864, their count the byte at +2880, the number of candidates the dword at +2876.
- V: mode 1 (pick): a unit already picked plays sound 0x66 and returns -1; with 3 picked message 0x20F is raised; else the unit is added, the count's old value goes to slotOut and sound 0x92 plays. The return value is the next candidate not yet picked, unless the list is full or a bit of the input module (+44) is set.
- V: else (unpick): a picked unit is removed, the later ones moved up (mode becomes 2, sound 0x93); a unit not picked removes nothing (mode 0, the last picked id is returned, sound 0x68).

## State touched

- Calls: [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md), [sub_1400F4BCC](sub_1400F4BCC.md)

## Notes

Was sub_1401A2C80. A page of UIAddonFFTOBarProfitDispatch (vtable 0x14070C568).

## Open questions

None recorded.
