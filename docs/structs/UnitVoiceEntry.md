# UnitVoiceEntry

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 48 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The object (at +16 of a 72-byte list node) that plays the menu and deployment voice lines of one voice pattern. The sound manager keeps one per pattern in its unit voice list.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="vtable"></a>`0x0` | vtable | `pointer` | V | The class ffto::Game::Sound::UnitVoice. |
| <a id="bank"></a>`0x8` | bank | `pointer` | V | The voice bank resource opened from the pattern's unit_path (VoicePattern +0x10); ready when its own +84 reads 1. |
| <a id="lifetime"></a>`0x10` | lifetime | `float32` | V | 20.0 when the entry is created and after each play; counts down while no cue is pending (the use as a lifetime is inferred). |
| <a id="delay"></a>`0x14` | delay | `float32` | V | Delay before the pending cue, in the unit of the sound frame step (ticks x scale / 300000 per update). |
| <a id="pattern"></a>`0x18` | pattern | `int32` | V | The voice pattern id the entry belongs to; UnitVoice_Request finds the entry by it. |
| <a id="pending_cue"></a>`0x1C` | pending_cue | `int32` | V | The cue waiting for the bank or the delay; cleared when played. |
| <a id="handles"></a>`0x28` | handles | `pointer` | V | List of the playing sound handles; finished handles are removed each update. |

## Behavior

- V: UnitVoiceEntry_Create fills the fields; UnitVoiceEntry_Play and UnitVoiceEntry_Update play or park cues; UnitVoiceEntry_Destroy releases the handles and the bank.

## Referenced by

- Read by: [UnitVoiceEntry_Play](../functions/UnitVoiceEntry_Play.md), [UnitVoiceEntry_Update](../functions/UnitVoiceEntry_Update.md)
- Written by: [UnitVoiceEntry_Create](../functions/UnitVoiceEntry_Create.md), [UnitVoiceEntry_Play](../functions/UnitVoiceEntry_Play.md), [UnitVoiceEntry_Update](../functions/UnitVoiceEntry_Update.md), [UnitVoice_Request](../functions/UnitVoice_Request.md)

## Notes

Offsets are from the object (node +16).

## Open questions

? what removes an entry whose lifetime ran out.
