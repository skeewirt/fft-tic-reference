# SceneUnit_IsOnScreen

- **Address:** `0x1400CB780`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `BOOL SceneUnit_IsOnScreen(const uint8_t *unit)`
- **Callers:** SceneUnit_Draw (0x14026D2BA), SceneObjects_DrawAll (0x14026E054)
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a drawn unit is on the screen, by the place the old picture gave it. In the Enhanced picture the answer is always yes.

## Behavior

- V: answers 1 for every unit while the dword 0x142E7FC98 is not 0 and 0x142E7FAFC is 1 (the free camera of the Enhanced picture; sub_140210AF0 sets the second at the start of a battle).
- V: answers 1 for the sprites 0x41 and 0x49 (+0x0A) always (the test is (sprite - 0x41) & 0xF7).
- V: else the unit's screen place decides: the word +0x12E from 38 to 474 and the word +0x130 from -31 to 271.
- V: so in the Enhanced picture a unit far off the screen gets its pieces, its shadow and its status icons like any other.

## Notes

Name is ours. Source: exe code read 2026-12-26. 74 bytes, read whole.

## Open questions

? which figures the sprites 0x41 and 0x49 are.
