# EffectCb_ScrollGrid6x4

- **Address:** `0x14034FB4C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_ScrollGrid6x4(short ctx, int slot, int emitter)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a grid of 6 by 4 sprite quads that show a scrolling texture window, with colour shading that fades toward the cell edges.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 8960 bytes: 2 buffers of 24 sprite records of 184 bytes (4 rows by 6 columns, 64 pixel row step and 64 pixel column step from x 133), initialises type 42, flag 31488, colour words -1, blend value from emitter +96. Sets scroll start from emitter +40/+42 plus 3 in both axes and the state to 2.
- V (state 2): when not paused and the step bit 1 is set, adds a speed (emitter +112/+116 blended by curve nibble +28>>28, times 16) along an angle (emitter +66/+72 blended by curve nibble +28 bits 8-11) to the scroll position (buffer +8936/+8940), wrapped modulo the texture window size (emitter +188/+190 divided by 2). Colours come from three curve values (emitter +36) or 128 if flag 0x40 of +26 is clear. For the 24 cells it writes the UV rectangle (scroll position plus the half-size) and colour values multiplied by the rows of tbl_EaseCurvesSetD (selected by emitter +98) shifting by cell, calls EffectNxd_SpriteKindA and links each record in the ordering table at the depth of emitter +104 (clamped 1..383). On step bit 4 it increments the age counter at buffer +8952. Toggles the buffer.
- V (state 3): two-call delayed free (flag at buffer +8956).
- V: 24 sprite quads per buffer by EffectNxd_SpriteKindA, ordering table qword_140DE2BC8+1769640.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_14034FB4C). Callback ids: 9, 15, 16, 20, 25, 26, 28, 31, 42, 57, 60, 63, 66, 68, 70, 73, 78, 90, 109, 110, 115, 121, 122, 138, 147, 149, 189. EffectCb_ScrollGrid2x2 (2 by 2 grid), EffectCb_ScrollGrid16x8 (16 by 8 grid) and EffectCb_WavyScrollGrid16x8 (16 by 8 grid with waving vertices) are the same scrolling-texture design with different grid sizes.

## Open questions

? The vertex coordinates of the quads are stored by the initial pass only; what screen area the 6 by 4 grid covers depends on the preset coordinates written in state 1 (columns from 133, rows of 64 pixels).
