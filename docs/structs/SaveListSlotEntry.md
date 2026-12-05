# SaveListSlotEntry

- **Kind:** structure
- **Area:** [Save data](../areas/save-data.md)
- **Size:** 240 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One entry of the save / load list (240 bytes), built by SaveLoadList_BuildEntries from a slot's summary block and shown by SaveLoadList_FillItem. Offsets below are the entry's; 'slot +N' is the offset in the slot bytes the builder copies from (the summary block starts at slot +256).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="slot_number"></a>`0x0` | slot_number | `int32` | V | Slot index; shown as index + 1 ('%02d'). |
| <a id="language"></a>`0x4` | language | `uint8` | I | From slot +280: the summary's language byte (by the summary descriptor's offset). |
| <a id="level"></a>`0x8` | level | `uint8` | V | Copied from slot +275 (the summary's level); the meaning comes from the save layout. |
| <a id="main_progress"></a>`0xC` | main_progress | `uint32` | V | Copied from slot +288 (a dword). I: the summary's main progress; SaveLoadList_FillItem compares it with Chapter game_progress (+0x8) to pick the chapter line. |
| <a id="play_mode"></a>`0x10` | play_mode | `uint8` | I | From slot +283 (the summary's difficulty level); FillItem uses it as a DifficultyLevel row key. |
| <a id="place"></a>`0x14` | place | `uint8` | V | From slot +278: the Town key for the place line (UITable_GetRowByKey on table 52). |
| <a id="slot_mode"></a>`0x18` | slot_mode | `uint8` | V | From slot +282; FillItem tests the values 2, 3 and 4. |
| <a id="next_event_id"></a>`0x1C` | next_event_id | `uint16` | I | From slot +284 (the summary's next event id). |
| <a id="slot_qword_68"></a>`0x20` | slot_qword_68 | `uint64` | ? | From slot +68; use not found. |
| <a id="portrait_units"></a>`0x28` | portrait_units | `uint8[128]` | I | Four 32-byte unit records copied from the slot, for the preview sprites. |
| <a id="flags_e8"></a>`0xE8` | flags_e8 | `uint8[4]` | ? | Four flag bytes (+232..+235) FillItem tests; meaning not decoded. |
| <a id="game_cleared"></a>`0xEC` | game_cleared | `uint8` | V | Non-zero when slot +281 is non-zero; drives the 'Clear' and 'HideClear' states (the name is inferred from the summary descriptor). |
| <a id="new_game_plus"></a>`0xED` | new_game_plus | `uint8` | I | 1 when slot +286 equals 1 (the summary's new-game-plus byte). |

## Behavior

- V: the summary descriptors of SaveSummary_Serialize place job at summary +0x12 (slot +274), level +0x13, place +0x16 (slot +278), situation +0x1A (slot +282), next event +0x1C, new game plus +0x1E, main progress +0x20 and the unit parameter block at +0x24.

## Referenced by

- Observed behaviours: [SaveSlotChapterLine](../behaviors/SaveSlotChapterLine.md)
- Read by: [SaveLoadList_FillItem](../functions/SaveLoadList_FillItem.md)
- Written by: [SaveLoadList_BuildEntries](../functions/SaveLoadList_BuildEntries.md)

## Notes

The entry is built once per list refresh; the list item reads it, nothing writes back to the slot. Bytes +0xA8..+0xE7 are not mapped.

## Open questions

? the use of the qword from slot +68 and of the four flag bytes at +232.
