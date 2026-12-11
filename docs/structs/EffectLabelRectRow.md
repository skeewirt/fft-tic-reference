# EffectLabelRectRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 4 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of BattleEffectLabelRectsLang0.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="uv"></a>`0x0` | uv | `uint16` | I | two separate bytes: the picture's x (+0) and y (+1) in a 256 x 256 label picture; the readers load them one by one |
| <a id="width"></a>`0x2` | width | `uint8` | I | width of the label in pixels |
| <a id="height_flags"></a>`0x3` | height_flags | `uint8` | I | height of the label picture in pixels (8..10 in stock); no flag bit is present |

## Referenced by

- Described by tables: [BattleEffectLabelRectsLang0](../tables/BattleEffectLabelRectsLang0.md), [BattleEffectLabelRectsLang1](../tables/BattleEffectLabelRectsLang1.md), [BattleEffectLabelRectsLang2](../tables/BattleEffectLabelRectsLang2.md), [BattleEffectLabelRectsLang3](../tables/BattleEffectLabelRectsLang3.md)

## Open questions

None recorded.
