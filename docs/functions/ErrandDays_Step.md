# ErrandDays_Step

- **Address:** `0x1401A2A14`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void ErrandDays_Step(void *picker, int direction, char wrap)`
- **Callers:** none direct (reached through the screen's function tables at 0x14070C530 and 0x143D33DE4)
- **Callees:** ErrandDays_Set, sub_1400F4BCC (sound), sub_1401A3488 (arrow animation)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the chosen number of days by one step, clamped or wrapped between the errand's two day bounds.

## Behavior

- V: the new value = the chosen days (picker object +0x99C) minus direction (+-1); without wrap it is clamped to [days_base, days upper] (object +0x9A8 and +0x9AC), with wrap it jumps to the other end when it leaves the range.
- V: when the value changed: ErrandDays_Set shows it, a sound cue is played and the arrow animation of the chosen direction runs.

## State touched

- Calls: [ErrandDays_Set](ErrandDays_Set.md), [sub_1400F4BCC](sub_1400F4BCC.md)

## Referenced by

- Appears in flows: [ErrandDayPickerFromBoardEntry](../flows/ErrandDayPickerFromBoardEntry.md)

## Notes

The picker object is the screen object plus 0x30 (the helper is given the screen pointer), so the offsets are reached as dword indices 603 (+0x99C), 606 (+0x9A8) and 607 (+0x9AC) from that pointer, not as the hex displacements. The bounds are copied from the board entry: +0x150 days_base (fewest) and +0x154 days upper (most).

## Open questions

None recorded.
