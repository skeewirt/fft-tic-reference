# Ai_BuildKeptUnits

- **Address:** `0x14038C840`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_BuildKeptUnits(int mode, int unit)`
- **Callers:** sub_140320E18, sub_14038BC00, sub_14038CA28, sub_14038CEC4, Ai_CanRemoveStatus, sub_14038D65C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list of units the AI's actions are aimed against for the plan in hand (one byte a unit), by side or for one unit; Ai_PlanActionTargets starts every action from it.

## Behavior

- V: for each of the 21 unit records it clears the unit's byte in g_AiKeptUnits, then sets it to 1 when the unit passes the common test and the mode's test; it returns 1 when it set any.
- V: the common test leaves out a unit whose AI flag byte (0x141872EDF + 16 x slot) has 0x10, a unit that has neither bit 0x80 of its byte at 0x141872EDC + 16 x slot nor bit 0x10 of its +0x62 status byte (status 11), and the acting unit (BYTE1 of qword_1418724CD) when the second argument is 0xFF (the flag byte and byte 0x141872EDC are read as byte_141872EE0 - 1 and - 4 through the walking side-byte pointer, +0x62 as unit +0x65 - 3, and bit 0x80 as the byte's sign).
- V: Battle_AITurnRun's first pass sets bit 0x80 of that byte only for a unit that is not KO'd without Reraise, not Stone (+0x62 bit 0x80), not Jumping (+0x61 bit 0x04) and without bit 0x01 of +0x65 (read in Battle_AITurnRun, not here); so a KO'd unit without Reraise is never kept, in any mode.
- V: mode 1 keeps the units whose side byte (0x141872EE0 + 16 x slot) is set (the other side), mode 2 those whose side byte is 0 (the acting unit's side), mode 3 only the unit named by the second argument; mode 0 keeps every unit past the common test.
- V: mode 4 keeps a unit only when the dword at its +0x64 (unit +0x65 - 1) has one of the bits 0x18020 or its +0x65 has bit 0x01.
- V: called with modes 0 (sub_140320E18, sub_14038BC00, sub_14038CA28, sub_14038D65C), 1 and 2 (sub_14038CEC4) and 3 (sub_14038CA28, sub_14038CEC4, Ai_CanRemoveStatus, sub_14038D65C).

## Notes

Name is ours. The kept list is read back only by Ai_PlanActionTargets (copied over g_AiPlanTargetUnits at each action) and sub_140388EB4.

## Open questions

? which statuses mode 4 tests: the dword at +0x64 runs past the last status byte (+0x65).
