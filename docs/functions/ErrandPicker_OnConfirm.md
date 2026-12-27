# ErrandPicker_OnConfirm

- **Address:** `0x1401A2E90`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void ErrandPicker_OnConfirm(void *page, int *request)`
- **Callers:** sub_14019DF88 (state 6)
- **Callees:** Announce_RaiseWithBattleArgs, sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns the unit picker's button (back, pick, confirm) into the picker's result code.

## Behavior

- V: request 0 (back): with nothing picked the result is 4 (leave, sound 104); else one unit is taken back (object +16, slot 6, argument 5) and the result is 25 while units remain.
- V: request 1 (pick): after the pick, the result is 7 when the count reaches the smaller of the candidates and 3, else 25; nothing when the count did not grow.
- V: request 2 (confirm): with nothing picked message 0x20E is raised; else the result is 7 (sound 14).
- V: another request gives -1.

## State touched

- Calls: [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md), [sub_1400F4BCC](sub_1400F4BCC.md)

## Notes

Was sub_1401A2E90. ErrandUnitPick_Input reads the result (7 and 8 are its messages).

## Open questions

None recorded.
