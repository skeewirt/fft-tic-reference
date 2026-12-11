# SituationCaptionObject

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The caption object a situation caption event (opcode 0xC4) fills and steps: the showing time and its counter.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by | Read by |
|---|---|---|---|---|---|---|
| <a id="elapsed"></a>`0x48` | elapsed | `float` | V | Counter cleared at the start (0x14023E335) and incremented by the frame delta in SituationCaption_Step (0x14013B7DE..0x14013B7F5). | [SituationCaption_Step](../functions/SituationCaption_Step.md) |  |
| <a id="duration"></a>`0x4C` | duration | `float` | V | The showing time in seconds, copied from the UISituationSubtitlesShowtime row +4 (0x14023E332); -1.0 after the caption has been hidden (0x14013B7E6). |  | [SituationCaption_Step](../functions/SituationCaption_Step.md) |

## Notes

Partial object: only the two fields the event opcode and the stepper use.

## Open questions

None recorded.
