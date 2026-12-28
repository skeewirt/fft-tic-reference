# ClutManager_Upload

- **Address:** `0x1402F7964`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void ClutManager_Upload(void)`
- **Callers:** sub_140210AF0, BattleLoad_StepFresh, sub_14030476C
- **Callees:** sub_14025FA60, sub_14025FE14

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies the palette manager's final image into the emulated video memory when it changed.

## Behavior

- V: when the manager's second dirty dword is set it calls sub_14025FE14 for the rectangle x 0, y 494, 256 x 14 with the arguments 0 and 480, and clears the dword.
- V: when the first dirty dword is set it calls sub_14025FA60 with the same rectangle and word_140C73B70 (the final image: 14 rows of 256 colours), then stores 0 in the first dword and 1 in the second.
- V (2026-12-26): a changed palette is therefore drawn one call after it was changed: the first call copies the image to the lines at y 494, the next one those lines to y 480, where they are drawn from.
- V (2026-12-27): the image pointer is loaded at 0x1402F79AF (g_ClutImage) and copied by the call at 0x1402F79CB; it writes no row of the image in between.

## Referenced by

- Observed behaviours: [SixteenSceneUnitsComeOnlyFromTheLookQueue](../behaviors/SixteenSceneUnitsComeOnlyFromTheLookQueue.md), [UnitColoursAreATintThenAFade](../behaviors/UnitColoursAreATintThenAFade.md)

## Notes

The name is ours (IDB: sub_1402F7964). I: sub_14025FA60 is the emulated LoadImage (it has dozens of callers that hand it a rectangle and pixels) and the target is g_SaveYoxPage, the 1024 x 512 word video memory.

## Open questions

? what sub_14025FE14 does with the same rectangle (I: a copy inside the video memory, by its arguments).
