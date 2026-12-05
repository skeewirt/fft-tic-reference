# SpriteDirectionTablesRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 1 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of SpriteDirectionTables.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="identity_16"></a>`0x0` | identity_16 | `uint8[16]` | V | bytes 0..15 in order; no reader |
| <a id="dir4_mirror_flags"></a>`0x10` | dir4_mirror_flags | `uint16[4]` | V | four words indexed by facing modulo 4: bit 1 set = mirror the sprite (0, 0, 2, 2); table exe.sprite.dir4_mirror_flags |
| <a id="overhead_icon_flag_masks"></a>`0x18` | overhead_icon_flag_masks | `uint32[22]` | V | per overhead status icon index 0..21, the scene flag bits (+348) that show it (sub_140266288); table exe.battle.overhead_icon_flag_masks |
| <a id="mirror_flags_dir16"></a>`0x70` | mirror_flags_dir16 | `uint8[32]` | V | 16 direction mirror flags (already named SpriteDir16MirrorFlags) |
| <a id="dir16_view_frame"></a>`0x90` | dir16_view_frame | `uint16[16]` | V | the view frame per 16-step direction: 1,2,2,3,3,4,4,5,5,4,4,3,3,2,2,1 (five views, mirrored on the far side); table exe.sprite.dir16_view_frame |
| <a id="dir4_view_base"></a>`0xB0` | dir4_view_base | `uint16[4]` | V | four words 0, 1, 1, 0: front or back view per facing, added to the motion or pose frame; table exe.sprite.dir4_view_base |

## Referenced by

- Described by tables: [SpriteDirectionTables](../tables/SpriteDirectionTables.md)

## Open questions

None recorded.
