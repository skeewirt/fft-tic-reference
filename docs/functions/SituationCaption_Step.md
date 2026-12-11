# SituationCaption_Step

- **Address:** `0x14013B7C4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SituationCaption_Step(void *caption, float delta)`
- **Callers:** not recorded
- **Callees:** sub_14013BAD0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Counts a situation caption's showing time and hides the caption when it is over.

## Behavior

- V: loads +76 (the duration stored from the UISituationSubtitlesShowtime row +4) as a float (0x14013B7E6), adds the frame delta to +72 and compares it with +76 (0x14013B7DE..0x14013B7F5); on reaching it the caption is hidden (sub_14013BAD0) and +76 is set to -1.0.
- V: so the row column is a showing time in seconds (the object field is loaded as the runtime copy at +0x4C of the stepped object).

## State touched

- Reads: [SituationCaptionObject.duration](../structs/SituationCaptionObject.md#duration)
- Writes: [SituationCaptionObject.elapsed](../structs/SituationCaptionObject.md#elapsed)

## Open questions

None recorded.
