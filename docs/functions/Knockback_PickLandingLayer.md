# Knockback_PickLandingLayer

- **Address:** `0x140304F44`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `int Knockback_PickLandingLayer(int direction, int x, int y)`
- **Callers:** Formula_KnockbackCalc
- **Callees:** Battle_IsTileOccupied

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

For a knockback: picks the height layer of the tile a target is pushed onto, and works out how far it falls.

## Behavior

- V: arguments: the direction (ecx: 0 = -y, 1 = -x, 2 = +y, 3 = +x) and the destination tile x (edx) and y (r8d). It returns -1 when x or y is negative or not below the map width and height (g_BattleMapSize bytes 0 and 1).
- V: heights are in half-steps: a tile's edge height = 2 x height (+2) + slope (+3 & 1Fh) x the edge's 2-bit corner field (+4, shift 0 = +x edge, 2 = -x, 4 = -y, 6 = +y). The target (g_BattleActingUnit: tile +0x4F / +0x50, layer = +0x51 bit 7) is measured at the edge it leaves, each layer of the destination at the edge it enters.
- V: a destination layer whose byte +6 has bit 0x01 counts as 255 (unusable). Layer 1 is the record 256 tiles on (the code reads its bytes at +802h..+806h).
- V: when both layers are higher than the target it returns -1. When one is higher, the other is taken only if the higher one's height minus its +5 low bits (I: its thickness) is at least the target's height + 4 (two steps of headroom); else -1. When neither is higher, the higher of the two is taken (layer 0 on a tie).
- V: the fall = the target's height - the landing layer's height (half-steps); it must not be negative.
- V: Battle_IsTileOccupied(x, y, layer, 0) must return -1 (free), else -1.
- V: on success the fall goes to the byte 0x1407B0791 and the byte 0x1407B0761 is copied to 0x1407B0792; it returns the layer (0 or 1).

## State touched

- Calls: [Battle_IsTileOccupied](Battle_IsTileOccupied.md)

## Referenced by

- Called by: [Formula_KnockbackCalc](Formula_KnockbackCalc.md)
- Observed behaviours: [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md)

## Notes

V: read whole in IDA (2026-11-30). Formula_KnockbackCalc then tests the chosen tile's own bytes (flag, depth, slope, terrain). The earlier version of this sheet described it as a tile flag reader; that was wrong.

## Open questions

? who reads the fall at 0x1407B0791 (I: the knockback's fall damage).
