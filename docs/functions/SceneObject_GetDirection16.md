# SceneObject_GetDirection16

- **Address:** `0x140272AE0`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int SceneObject_GetDirection16(int16_t slot)`
- **Callers:** EventUnitRows_Reset, sub_1402238C4, sub_14023A0B4, sub_140240F34, sub_1402DB09C
- **Callees:** SceneObject_FindBySlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The way the unit in a drawing slot faces, in sixteenths of a turn.

## Behavior

- V: finds the object with SceneObject_FindBySlot and returns its facing word (+0x7C, 4,096 a turn) divided by 256, modulo 16; the division rounds toward 0, so a negative word gives 0 or a negative number.
- V: returns -1 when no unit is drawn in the slot.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Referenced by

- Called by: [EventUnitRows_Reset](EventUnitRows_Reset.md)

## Notes

Source: exe code read 2026-12-26. 51 bytes, read whole.

## Open questions

None recorded.
