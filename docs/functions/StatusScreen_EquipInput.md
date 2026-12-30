# StatusScreen_EquipInput

- **Address:** `0x14012579C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `uint8_t StatusScreen_EquipInput(uint8_t *addon, int32_t *next_state, uint32_t input_a, uint32_t input_b)`
- **Callers:** sub_140115638
- **Callees:** Input_TestAction, sub_140152494, sub_1400FCDF8, sub_1400FCEE8, sub_1401251E8, sub_140295D2C, sub_1401270AC, UnitEquipPanel_StepCursor, StatusScreen_EquipGuideKind, sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The Status screen's per-frame input on the Equip & Abilities card (state 1200): confirm opens the slot's list, back leaves, the other keys open their pages, else the cursor step.

## Behavior

- V: confirm (action 0x1A, or the radio menu's changed byte addon +3000, set by a pointer press) with the row (addon +3868) 5..9 asks for state 1301 (the ability list), with any other row for 1201 (the equipment list).
- V: before that it refuses in some modes with a message (sub_140152494): row 5 (the job command) unless the byte addon +7264 is 2 or 3 (message 12); row 6 (the second command) when the dword addon +7272 is 1 (message 35); every row in mode addon +7348 = 5 or when sub_1400FCDF8 answers 0 (messages 202..207).
- V: back (action 0x1B) asks for state 1100; action 0x80 for 1210, 0x93 for 1206 and 0x83 for 1205 (each refused in modes 2..5 of addon +7264).
- V: otherwise, unless a tip is open (sub_1401251E8) or the description text mode toggles (sub_140295D2C on the panel at addon +968) or a row animation plays (sub_1401270AC), it calls UnitEquipPanel_StepCursor; when the row changed it posts message 104 with the guide kind of StatusScreen_EquipGuideKind.

## State touched

- Calls: [Input_TestAction](Input_TestAction.md), [UnitEquipPanel_StepCursor](UnitEquipPanel_StepCursor.md), [StatusScreen_EquipGuideKind](StatusScreen_EquipGuideKind.md), [sub_1400F4BCC](sub_1400F4BCC.md)

## Referenced by

- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)

## Notes

Read whole (2026-12-11). The row decides only equipment (1201) against ability (1301); which list opens is decided later from the row by the list builders. The byte addon +7264 is the state of the unit shown (UnitSummary_GetState); with 4 (away on an errand) every row answers message 17, and Party_GetSlotState is not asked before a list opens.

## Open questions

? the modes held in addon +7272 and +7348.
