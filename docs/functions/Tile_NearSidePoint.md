# Tile_NearSidePoint

- **Address:** `0x140261D9C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `short Tile_NearSidePoint(const unsigned short *place, short *out, short inside)`
- **Callers:** sub_140262D90, UnitSprite_DepthSort
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

As Tile_NearCornerPoint, from where a unit is and not from its tile's corner: 14 units towards the camera on both axes, less `inside`.

## Behavior

- V: for a unit between tiles; the height is less 12. The callers give the same 1 or 5.

## Referenced by

- Called by: [UnitSprite_DepthSort](UnitSprite_DepthSort.md)

## Open questions

None recorded.
