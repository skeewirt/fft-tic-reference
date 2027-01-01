# UnitSummaryRecord

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 100 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 100-byte unit summary built by sub_1402C1628 and kept by the status screen at +7264 (copied by StatusScreen_SetSummary).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unit_kind"></a>`0x0` | unit_kind | `uint8` | V | The unit kind byte; the tabs refresh by it. |
| <a id="chara_color_skin"></a>`0x4` | chara_color_skin | `int32` | V | The Chara chara_color_skin of the unit's character (the character byte is the save record +0). |
| <a id="value_8"></a>`0x8` | value_8 | `int32` | ? | The value of MenuEntry_IsGuest / sub_14036099C; its meaning is open. |
| <a id="stats"></a>`0x14` | stats | `uint32[15]` | V | Stat dwords (+20..), copied from the caller's word list; StatusScreen_ShowStatDeltas adds the screen's base stats to them. |

## Behavior

- V: StatusScreen_BuildSkinList reads +4 (as screen +7268); StatusScreen_ShowStatDeltas reads the stat dwords.

## Notes

Bytes between the listed members were not described.

## Open questions

? the meaning of +8.
