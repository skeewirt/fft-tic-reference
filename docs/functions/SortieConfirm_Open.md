# SortieConfirm_Open

- **Address:** `0x1402477C8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int SortieConfirm_Open(int kind, unsigned int id)`
- **Callers:** sub_1402482F8 (3 sites), WorldMap_ScreenInput
- **Callees:** SortieConfirm_GetRow, SortieConfirmWindow_Fill

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the sortie confirm window for a battle when its SortieConfirm row asks for one, and sets the world-map state that waits for the answer.

## Behavior

- V: row = SortieConfirm_GetRow(kind, id). Returns 0 (no window) when the row is null, when row byte +0x2C (column shows_window) is 0, when kind is 2, or when kind is 1 with byte_1407831F8 set and the dword xmmword_1407831FC differs from dword_140D493E8.
- V: the left face number is row dword +0x14 (column left_face), replaced by the look byte (+0) of the first save record (0x1411A7D10 + 600 n, n below 54, record byte +1 not 0xFF) whose look is 1, 2 or 3.
- V: when the battle-screen agent ([[qword_143CD9DA8 + 16] + 0x90]) is active (vtable slot +0x10, one argument), calls SortieConfirmWindow_Fill on the addon at agent +0x70 with kind, row dwords +0x04, +0x08, +0x0C, +0x10, the left face, +0x18, +0x1C, +0x20 and key 0.
- V: then dword_140D8DC80 = 0, byte 0x140783204 = -1 (or the road byte of the last route step), byte_140D4003E = 0, dword_140D8DC7C = kind, dword_140D8DC78 = 1; returns 1.

## State touched

- Calls: [SortieConfirm_GetRow](SortieConfirm_GetRow.md), [SortieConfirmWindow_Fill](SortieConfirmWindow_Fill.md)
- Reads: [g_SortieConfirmTable](../globals/g_SortieConfirmTable.md)

## Referenced by

- Called by: [WorldWalk_RunTask](WorldWalk_RunTask.md)
- Observed behaviours: [SortieConfirmButtonListUsesRowZeroOnly](../behaviors/SortieConfirmButtonListUsesRowZeroOnly.md), [WorldMapEventPutOff](../behaviors/WorldMapEventPutOff.md)

## Open questions

? how the code that waits for the answer reads the world-map state words dword_140D8DC78 / 7C / 80.
