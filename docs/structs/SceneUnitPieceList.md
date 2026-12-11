# SceneUnitPieceList

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The piece-list header object that a scene unit points to at +888: the draw count, the sprite record kind and the two layer bytes that the overhead status icon builder fills before the list is drawn. Only the fields the icon path and the kind recolour test read are listed.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="piece_count"></a>`0x3` | piece_count | `uint8` | V | Passed as the count argument of SceneUnit_DrawList by SceneUnit_BuildStatusIconPieces. |  |
| <a id="sprite_kind"></a>`0x4` | sprite_kind | `uint16` | V | Sprite record kind; its low 5 bits index SpriteEffectKindFlags in sub_140260CF0. |  |
| <a id="layer_byte_a"></a>`0x12` | layer_byte_a | `uint8` | V | Set by SceneUnit_BuildStatusIconPieces: row 1 of SpriteLayerByteRows by icon index (icons 1..19), the projectile kind table's byte for a projectile, 0x72 for icon 21; consumed later in the draw list (what it selects is not decoded). | [SceneUnit_BuildStatusIconPieces](../functions/SceneUnit_BuildStatusIconPieces.md) |
| <a id="layer_byte_b"></a>`0x13` | layer_byte_b | `uint8` | V | Row 2 of SpriteLayerByteRows by icon index (plus 12 for icons 9 and 10 while the blink word is non-zero); row 0 by projectile kind on the projectile path; 0xB0 for icon 21, 0xBC while it blinks. | [SceneUnit_BuildStatusIconPieces](../functions/SceneUnit_BuildStatusIconPieces.md) |

## Behavior

- V: the icon index (scene unit +881, 0..21) is the column of the three SpriteLayerByteRows rows; indexes 20 and 21 are split off before the table is read, so its columns 20..23 are never reached.

## Notes

Partial. Sheets: SceneUnit_BuildStatusIconPieces, sub_140260CF0, SceneUnit_CycleStatusIcon.

## Open questions

? what the two layer bytes select inside SceneUnit_DrawList; ? the rest of the header.
