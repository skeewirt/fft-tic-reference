# Brightness_ApplyRow

- **Address:** `0x1400B6CF8`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void Brightness_ApplyRow(void *settings)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fetches the Brightness row of the chosen setting and hands its value to the renderer.

## Behavior

- V: fetches table 137 (Brightness, cached in qword_143CDA038, whose only references are in this function; NxdRegistry_Find at 0x1400B6DC0) by the setting at argument +19.
- V: reads only the row dword +8 (0x1400B6E86, 0x1400B6EA1) and stores it as the brightness value for the renderer and in dword_142C81A40; +0 and +4 are never read.

## Referenced by

- Called by: [sub_1402CF768](sub_1402CF768.md)

## Open questions

None recorded.
