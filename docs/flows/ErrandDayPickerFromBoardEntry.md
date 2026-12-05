# ErrandDayPickerFromBoardEntry

- **Kind:** flow
- **Area:** [Errands](../areas/errands.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the chosen number of days of a dispatch is set from the board entry and confirmed.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 open"></a>1 open | [ErrandDays_Open](../functions/ErrandDays_Open.md) | V | Copies the board entry into the screen (+0x858) and shows days_base and the upper bound as the day period text. |
| <a id="2 show"></a>2 show | [ErrandDays_Set](../functions/ErrandDays_Set.md) | V | Sets the chosen value (+0x99C), rebuilds its text and greys the arrow at the end of the range. |
| <a id="3 step"></a>3 step | [ErrandDays_Step](../functions/ErrandDays_Step.md) | V | Each press moves the value by one, clamped or wrapped between the two bounds. |
| <a id="4 confirm"></a>4 confirm | [ErrandDays_Set](../functions/ErrandDays_Set.md) | V | The confirm case of the screen's input copies the chosen days over days_base (+0x9A8). |

## Behavior

- V: the bounds are the board entry's +0x150 (days_base) and +0x154 (days upper); the entry's days upper bound is record word 7.

## Open questions

None recorded.
