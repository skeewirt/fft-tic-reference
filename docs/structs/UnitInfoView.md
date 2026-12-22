# UnitInfoView

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 212 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What a unit panel shows, in one block: the battle screen holds two (one a side), the Status screen builds its own. UnitInfoPanel_Fill turns it into texts, gauges and a face.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="face"></a>+156 | face | `int32` | V | The face picture, given to FaceWidget_SetFace. |
| <a id="level"></a>+160 | level | `int32` | V | Level. |
| <a id="exp"></a>+164 | exp | `int32` | V | EXP. |
| <a id="hp"></a>+168 | hp | `int16` | V | HP. |
| <a id="hp_max"></a>+170 | hp_max | `int16` | V | Maximum HP; a gauge's maximum is at least 1. |
| <a id="mp"></a>+172 | mp | `int16` | V | MP. |
| <a id="mp_max"></a>+174 | mp_max | `int16` | V | Maximum MP. |
| <a id="ct"></a>+176 | ct | `int16` | V | CT; the figure is hidden while it is negative. |
| <a id="brave"></a>+178 | brave | `int16` | V | Brave. |
| <a id="faith"></a>+180 | faith | `int16` | V | Faith. |
| <a id="zodiac"></a>+182 | zodiac | `int16` | V | Zodiac sign. |
| <a id="empty"></a>+184 | empty | `uint8` | V | Not 0: there is no unit, the panel is left as it is. |
| <a id="unknown_figures"></a>+185 | unknown_figures | `uint8` | V | Set from the battle record's byte +6 bit 0x04. |
| <a id="unit_slot"></a>+188 | unit_slot | `int32` | V | The unit's slot in the battle unit table; -1 when the view was made for a unit outside it (the Status screen). |
| <a id="button_guide"></a>+192 | button_guide | `int32` | I | 1 shows the panel's button hint. |
| <a id="face_colours"></a>+196 | face_colours | `int32` | I | Second argument of FaceWidget_SetFace. |
| <a id="flags"></a>+200 | flags | `uint32` | ? | Bit 0x01 and bit 0x1000 are tested in the fill; their meaning is not read. |
| <a id="sex"></a>+204 | sex | `int32` | I | Chooses the sign beside the name. |
| <a id="hp_preview"></a>+208 | hp_preview | `int16` | V | HP after the previewed action; -1 = none. |
| <a id="mp_preview"></a>+210 | mp_preview | `int16` | V | MP after the previewed action; -1 = none. |

## Behavior

- V: UnitInfo_FillFromBattleUnit fills it from a battle record; BattleMain_UpdateFrame hands the changed one to UnitInfoPanel_Fill, which reads it.

## Open questions

? the bytes before +156 (texts and the job line's figures).
