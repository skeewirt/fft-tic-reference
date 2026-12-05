# Opening_LoadBackground

- **Address:** `0x140380020`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void Opening_LoadBackground(int image, void *out)`
- **Callers:** OpeningMenu_Task, OpeningMessage_Step, OpeningTask_7, Opening_LoadMessageSprites, sub_1403325E4
- **Callees:** GameData_ReadSectors, sub_140010F50, sub_1403D2004, sub_1403D21F0, MemFile_Read, sub_1403D21C8, sub_14041FB00

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads one of the opening's background images into a buffer, unless it is the one loaded last.

## Behavior

- V: nothing happens when image equals the last one loaded (dword_141876EF4).
- V: image 0 is the file fftpack/tex/opnbk/opntitle.tex, read whole and handed to sub_14041FB00.
- V: image n (1..7) is read from packed file 878: sectors dword_140693038[n] .. [n + 1] (2048 bytes each), exe.opening.background_sectors.

## State touched

- Calls: [GameData_ReadSectors](GameData_ReadSectors.md), [MemFile_Read](MemFile_Read.md)

## Notes

Name is ours (was sub_140380020).

## Open questions

None recorded.
