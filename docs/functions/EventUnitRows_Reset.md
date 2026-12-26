# EventUnitRows_Reset

- **Address:** `0x140236300`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventUnitRows_Reset(void)`
- **Callers:** sub_1402024A8, sub_14020E578, sub_140236378
- **Callees:** SceneObject_FindBySlot, SceneObject_GetDirection16

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resets what an event keeps for each drawing slot: a 7-byte row and two words.

## Behavior

- V: for the drawing slots 0..20: row (0x142FEC580 + 7 x slot) byte +4 = 0, byte +6 = 0, byte +5 = the way the slot's unit faces in sixteenths of a turn (SceneObject_GetDirection16), 0xFF when no unit is drawn there; the slot's words at 0x142FEC620 and 0x142FEC650 = 0.
- V: the word index is tested against 21 words by the compiler (0x140236342): a slot past 20 ends the program (0x1404200F8) instead of writing.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [SceneObject_GetDirection16](SceneObject_GetDirection16.md)

## Notes

Source: exe code read 2026-12-26. 118 bytes, read whole.

## Open questions

? the rows' bytes +0 to +3.
