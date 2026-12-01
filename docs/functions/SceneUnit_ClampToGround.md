# SceneUnit_ClampToGround

- **Address:** `0x140266180`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_ClampToGround(void *scene)`
- **Callers:** SceneObjects_StepStates
- **Callees:** sub_140262CAC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Each frame, keeps a battle unit's sprite from sinking below the ground under it, unless it is flagged airborne; also runs a short hover and settle.

## Behavior

- V: does nothing while the flag dword +0x160 has a bit of 0x240 (MoveProgram_Rise and MoveProgram_RiseWithSound set 0x200, MoveProgram_HopHome clears it).
- V: otherwise, with the scene unit's +0x8F bit 0x10 it counts the word +0x80 up to 12 and then sets the word +0x82 from a small table of offsets (none for a unit whose +0x12C & 3 is 1); without it (and outside battle state 21) it counts +0x80 down and, while it is not 0, puts the height on the ground (sub_140262CAC).
- V: then, when the height word +0x4E is greater (lower on screen) than the ground sub_140262CAC gives, it sets the height (+0x4E and the fixed-point +0x28) to that ground.
- V (seen live 2026-11-30): during a test dash from a tile at height -12 to a unit at height 0 with MoveProgram_ToTarget (program 4, with height), it put the height back to -12 on the first four frames, so the sprite ended at -7; a settle step (program 3) afterwards brought it to 0.

## Notes

Read whole in IDA (2026-11-30); was sub_140266180. I: sub_140262CAC is the ground height under the sprite at its current position (the clamp stopped once the sprite was over the lower tile).

## Open questions

? what +0x80 / +0x82 animate (I: a small hover).
