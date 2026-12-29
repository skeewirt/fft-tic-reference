# ErrandDays_Set

- **Address:** `0x1401A33D0`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void ErrandDays_Set(void *screen, int days)`
- **Callers:** ErrandDays_Open, ErrandDays_Step
- **Callees:** FormatArgs_Push, GUINode_PlayShowHide

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the chosen number of days, formats it into the picker's text and greys the arrow at either end of the range.

## Behavior

- V: object +0x99C = days; the number is pushed as a format argument of the text at +2712 and the text is rebuilt.
- V: plays 'Grayout' on the arrow node at +2488 when days equals the upper bound (+0x9AC) and on the node at +2496 when it equals days_base (+0x9A8); otherwise the 'Default' state.
- V: the confirm case of the screen's input copies +0x99C over +0x9A8, so the chosen days replace days_base for the dispatch.

## State touched

- Calls: [FormatArgs_Push](FormatArgs_Push.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md)

## Referenced by

- Appears in flows: [ErrandDayPickerFromBoardEntry](../flows/ErrandDayPickerFromBoardEntry.md), [ErrandDayPickerFromBoardEntry](../flows/ErrandDayPickerFromBoardEntry.md)
- Called by: [ErrandDays_Open](ErrandDays_Open.md), [ErrandDays_Step](ErrandDays_Step.md)

## Notes

Read in the decompilation. The confirm copy is in ErrandPicker_OnStateChange (case 9).

## Open questions

None recorded.
