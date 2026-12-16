# BattleMap_GetTileField

- **Address:** `0x140249088`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char BattleMap_GetTileField(int field, int x, int y, int level)`
- **Callers:** EventMoveTargets_Rewrite, sub_14021F414, sub_140236468
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads one field of a battle tile by number.

## Behavior

- V: 0 surface, 1 byte 1, 2 height, 3 slope height, 4 depth, 5 the slope byte, 6 thickness, 8 byte 6 bit 1, 9 byte 6 bits 2..3, 10 byte 6 bits 4..6, 11 byte 7 low half, 12 byte 5 bit 5, 13 byte 5 bit 6; any other number reads -1.

## Referenced by

- Called by: [EventMoveTargets_Rewrite](EventMoveTargets_Rewrite.md), [sub_140236468](sub_140236468.md)

## Notes

No caller asks for field 10.

## Open questions

None recorded.
