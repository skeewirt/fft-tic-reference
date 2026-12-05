# UnitVoiceEntry_Play

- **Address:** `0x1401D8500`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void UnitVoiceEntry_Play(void *entry, int cue, float delay)`
- **Callers:** UnitVoice_Request, UnitVoiceEntry_Update
- **Callees:** sub_1400991A0, sub_14009B3C8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays a cue on a unit voice entry at once when its bank is ready and the delay is spent; otherwise parks the cue.

## Behavior

- V: when the bank (+8) is ready (resource +84 == 1) and the delay <= 0: appends a handle node to the list at +40, starts the sound with sub_1400991A0(handle, cue), clears the pending cue (+28) and resets the lifetime (+16) to 20.0.
- V: otherwise stores the delay (+20) and the cue (+28) for UnitVoiceEntry_Update.

## State touched

- Reads: [UnitVoiceEntry](../structs/UnitVoiceEntry.md)
- Writes: [UnitVoiceEntry](../structs/UnitVoiceEntry.md)

## Referenced by

- Called by: [UnitVoiceEntry_Update](UnitVoiceEntry_Update.md), [UnitVoice_Request](UnitVoice_Request.md)

## Open questions

None recorded.
