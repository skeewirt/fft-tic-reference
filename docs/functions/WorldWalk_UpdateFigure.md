# WorldWalk_UpdateFigure

- **Address:** `0x1403423B8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldWalk_UpdateFigure(void)`
- **Callers:** WorldMap_InitLocations, sub_140246A14, sub_140246C04, sub_1402CD448 (and a data table at 0x143D3E6BC)
- **Callees:** Math_RotateTranslateVector

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns the walk figure's change flags into the figure's animation id and its drawn position.

## Behavior

- V: when bit 1 of the figure flags (qword_140D493E0) is set: the animation id (dword_140D493FC) = ((heading + 256) >> 9 & 7) + 2 x (flags & 4 | 8), heading being the high dword of the flags; when it differs from the old one, two animation counters are reset; bit 1 is cleared.
- V: when bit 0 is set: the figure position (qword_140D493F0) is rotated and translated into the drawn position (dword_140D49410 / 14) with Math_RotateTranslateVector; bit 0 is cleared.
- I: the animation id is the figure's walking direction (8 directions); its only other reader compares it with a widget animation id.

## State touched

- Calls: [Math_RotateTranslateVector](Math_RotateTranslateVector.md)
- Reads: [g_WorldWalkFigure](../globals/g_WorldWalkFigure.md)
- Writes: [g_WorldWalkFigure](../globals/g_WorldWalkFigure.md)

## Referenced by

- Appears in flows: [WorldMapWalkAlongARoad](../flows/WorldMapWalkAlongARoad.md)

## Notes

The heading is rounded to one of 8 directions (a 1/4096-turn value, +256 for rounding, shifted by 9).

## Open questions

None recorded.
