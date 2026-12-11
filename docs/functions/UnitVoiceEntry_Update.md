# UnitVoiceEntry_Update

- **Address:** `0x1401D8308`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void UnitVoiceEntry_Update(void *entry, void *frame)`
- **Callers:** sub_1401D6988 (the per-frame sound update)
- **Callees:** UnitVoiceEntry_Play, sub_140099250, sub_140099DCC, sub_140099E80, sub_1404F7D10

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame step of a unit voice entry (a vtable method): counts the delay down, plays the pending cue, ages the entry and drops finished handles.

## Behavior

- V: while a cue is pending (+28) the delay (+20) falls by ticks * scale / 300000 (frame +8 times +32) and is floored at 0; the pending cue is played (UnitVoiceEntry_Play) when the bank is ready and the delay is <= 0.
- V: when no cue is pending the lifetime (+16) counts down.
- V: finished handles in the list (+40) are removed.

## State touched

- Calls: [UnitVoiceEntry_Play](UnitVoiceEntry_Play.md)
- Reads: [UnitVoiceEntry](../structs/UnitVoiceEntry.md)
- Writes: [UnitVoiceEntry](../structs/UnitVoiceEntry.md)

## Referenced by

- Called by: [SoundManager_Update](SoundManager_Update.md)

## Open questions

? what ends the entry when the lifetime reaches 0 (its remover is not read).
