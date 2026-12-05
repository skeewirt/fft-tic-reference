# RenderState_SetDepthBias

- **Address:** `0x1403D2E3C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void RenderState_SetDepthBias(int bias, int a, int b)`
- **Callers:** DrawList_Submit
- **Callees:** Float_ToHalf

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes three depth-bias values into the current render state, each divided by 1000 and stored as a half float.

## Behavior

- V: each argument is converted to float, divided by 1000.0 (dword_1407230F8) and turned into a half float (Float_ToHalf); the three halves become words 1, 2 and 3 of the render state's qword +112, then bits 13..15 of that qword are cleared.
- V: DrawList_Submit calls it with the draw-mode variant's bias (renderer +147716 + 24 x variant, converted to int) and the variant entry's floats at +8 and +12; and with three zeros to clear it after the batch.

## State touched

- Calls: [Float_ToHalf](Float_ToHalf.md)

## Notes

Name is ours (was sub_1403D2E3C).

## Open questions

? what the second and third values are (the variant entry's +8 and +12).
