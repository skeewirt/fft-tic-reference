# SortieConfirmWindow_Fill

- **Address:** `0x140144E24`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SortieConfirmWindow_Fill(UIAddonFFTOBattleSortieConfirm *a1, int kind, int map, int basePicture, int secondPicture, int eventText, int leftFace, int maxUnitsText, int rightFace, int threatText, int rowKey)`
- **Callers:** SortieConfirm_Open
- **Callees:** UITable_GetRowByKey, IconBase_FormatPath, PlaceName_GetText, FaceNumber_Remap, FaceTexture_FormatName

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the sortie confirm window: title, pictures, three text lines, two faces and the button captions.

## Behavior

- V: works on the node 'SortieConfirmWindow'. Default button captions: kind 1 or 2 -> text 1508 ('Enter') and 1509 ('Back'); other kinds -> 1510 ('Fight') and 1511 ('Flee').
- V: UITable_GetRowByKey(54, rowKey): button count (addon +0x178) = max(row dword +0x28 + 1, 2); up to two dwords copied from the list that starts at row + dword +0x24 (column button_texts) over the defaults; state 'Button%02d' with the count; button k below count - 1 gets list entry k, the last button always gets the second default caption (0x140145731).
- V: base picture argument 1..26 -> IconBase_FormatPath on 'Image00'; second picture argument -1 -> UITexturePath_FromRow(2) on 'Image01' and part +144 = 1.
- V: map argument -> Map (table 60) row, PlaceName_GetText(row dword +8) -> 'TextBoardTitle' / 'Title'; text ids -> 'Text01' (event text), 'Text00' (max units text) and 'Text02' (threat text), node +248.
- V: the two face arguments go through FaceNumber_Remap and FaceTexture_FormatName into the Eye and Mouth parts of 'FaceL' and 'FaceR'.
- V: its only caller (SortieConfirm_Open, 0x1402478D4) passes row key 0 (a caller-side address, read in SortieConfirm_Open), so only SortieConfirm row 0's button list can ever be used (that list is empty).
- V: reads the Map row's +8 (place_name) at 0x14014524C only; the block copy at 0x140144F24 is from another table's row (UITable_GetRowByKey(0x36) at 0x140144EE6).

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [IconBase_FormatPath](IconBase_FormatPath.md), [PlaceName_GetText](PlaceName_GetText.md), [FaceNumber_Remap](FaceNumber_Remap.md), [FaceTexture_FormatName](FaceTexture_FormatName.md)

## Referenced by

- Called by: [SortieConfirm_Open](SortieConfirm_Open.md)
- Observed behaviours: [ArrayColumnsAreReadFromRowStart](../behaviors/ArrayColumnsAreReadFromRowStart.md), [SortieConfirmButtonListUsesRowZeroOnly](../behaviors/SortieConfirmButtonListUsesRowZeroOnly.md)

## Notes

The button list column therefore never changes a caption in the game as shipped; rows other than 0 are unreachable through this window.

## Open questions

? whether the list was meant to be read with the row's own key.
