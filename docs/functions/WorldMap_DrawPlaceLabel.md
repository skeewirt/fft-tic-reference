# WorldMap_DrawPlaceLabel

- **Address:** `0x1403433FC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_DrawPlaceLabel(void *out)`
- **Callers:** sub_140246C04 (a frame of the old world map)
- **Callees:** sub_1402CCD48, UiAnim_DrawFrame

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws the label of the place under the cursor on the old world map, as one frame of a widget animation.

## Behavior

- V: nothing when bit 0x2000 of 0x141D32E14 is set or the cursor's place (dword 0x140D496C4, counted from 1) is 0.
- V: the animation is number 54 + that dword in UiAnim_DrawFrame's list of scripts (55 for place 0, 101 for place 46; the table has 123; I: each is the place's name), drawn at the marker's place on the screen (+40 / +44 of its record in 0x140D4AFD0).
- V: its brightness (0x140D496C8) grows by 8 a frame up to 128; WorldMap_ScreenInput and three more functions write both dwords.
- M: it runs every frame behind the new map, which covers it (seen 2026-12-23: a place number past the table made it read a wrong script and fault).

## State touched

- Calls: [UiAnim_DrawFrame](UiAnim_DrawFrame.md)

## Open questions

None recorded.
