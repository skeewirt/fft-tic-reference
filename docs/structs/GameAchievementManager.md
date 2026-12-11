# GameAchievementManager

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 3520 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The achievement manager singleton (g_GameAchievementManager): the telemetry descriptors, the platform object map and the per-achievement state bytes. Only the fields below were read.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="descriptor_count"></a>`0x18` | descriptor_count | `int32` | V | Number of AchievementTelemetryDescriptor records (at most 50). |
| <a id="descriptors"></a>`0x20` | descriptors | `AchievementTelemetryDescriptor[]` | V | 24-byte descriptors, filled by Achievement_LookupTelemetryRow. |
| <a id="platform_object_map"></a>`0x4C8` | platform_object_map | `hash map` | V | Hash map achievement key -> platform achievement object pointer (+1224), filled by AchievementManager_LoadTelemetryLinks. |
| <a id="achieved_byte"></a>`0xD0F` | achieved_byte | `uint8` | V | Achieved state byte (+3343), updated by AchievementManager_SetProgress; the byte at +3344 starts the 168-byte save block. |
| <a id="save_block"></a>`0xD10` | save_block | `uint8[168]` | V | The 172-byte achievement save block (+3344..+3511, plus a dword at +3512) filled by AchievementManager_MergeTelemetryState. |
| <a id="progress_bytes"></a>`0xD41` | progress_bytes | `uint8[]` | V | Per-achievement progress value bytes (+3393), index = achievement key 1..0x31, written by AchievementManager_SetProgress. |
| <a id="list_marks_row6"></a>`0xD74` | list_marks_row6 | `uint8[26]` | V | Mark bytes set by the AchievementArray check of row 6 (list 81), indexed by the element index returned by AchievementArray_FindListEntry (+3444). |
| <a id="list_marks_row1"></a>`0xD8E` | list_marks_row1 | `uint8[16]` | V | Mark bytes of row 1 (list 83), +3470. |
| <a id="list_marks_row3"></a>`0xD9E` | list_marks_row3 | `uint8[12]` | V | Mark bytes of row 3, +3486. |
| <a id="list_marks_row5"></a>`0xDAA` | list_marks_row5 | `uint8[7]` | V | Mark bytes of row 5, +3498. |
| <a id="list_marks_row4"></a>`0xDB1` | list_marks_row4 | `uint8[10]` | V | Mark bytes of row 4, +3505. Row 2's check (0x1400DD94C) reuses the same arrays; which one it marks was not recorded. |

## Behavior

- V: freed as 3520 bytes by the destructor thunk sub_1400E1A8C. Vtables at 0x140703D28 / 0x140703D50 / 0x140703D60.

## Referenced by

- Observed behaviours: [AchievementArrayChecksMarkLists](../behaviors/AchievementArrayChecksMarkLists.md)

## Notes

Behaviour: AchievementArrayChecksMarkLists.

## Open questions

? the rest of the object; which byte the achieved and seen flags are (+3343 / +3344 serve both as achieved bytes and as the start of the save block).
