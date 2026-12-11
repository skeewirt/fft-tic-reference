# AbilityEventPair

- **Kind:** structure
- **Area:** [Job list and unlock](../areas/job-list.md)
- **Size:** 4 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One entry of the 15-entry pair list the change-job preview screen walks: a key and the event variable to set when the selected unit's key byte matches.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="key"></a>`0x0` | key | `uint16` | V | Compared with byte +114 of the selected party unit (the look marker byte). The list ends at the key 0xFFFF. In the stock list the keys are small marker values (13 to 52) and the two special values 162 and 163. |
| <a id="event_variable"></a>`0x2` | event_variable | `int16` | V | The event variable written with the value 12 when the key matches (EventVar_Write). |

## Behavior

- V: JobChange_PreviewScreenStep is the only reader of the list: it walks every entry until the 0xFFFF key and writes the variable of each entry whose key equals the unit's byte +114; when the key is 15 or 72 and two or more party units carry 15 or 72 the write is skipped.

## Referenced by

- Described by tables: [AbilityEventPairs](../tables/AbilityEventPairs.md)

## Notes

Detail and evidence: the function sheet JobChange_PreviewScreenStep.

## Open questions

? which story events the stock variables belong to; ? what the value 12 means to the variable's readers.
