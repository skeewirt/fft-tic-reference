# EffectCamera_TurnForTile

- **Address:** `0x140381B58`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectCamera_TurnForTile(short place_then_angles[3])`
- **Callers:** EffectCamera_SetAnglesTarget
- **Callees:** BattleMap_GetTileRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Chooses the camera direction for an effect from which a tile can be seen: takes a tile (x, level, y) and puts the camera's angles in its place.

## Behavior

- V: viewing angle and roll are the renderer's present ones; the direction is the present one rounded down to an eighth of a turn and into 0..4095 (& 0xE00), also when the tile can be seen or is hidden from everywhere.
- V: the corner is (direction >> 10) & 3, its bit 8 >> corner (0x14071F1CC) in the low half of the tile's byte 7 (set = hidden). Hidden there and not from all four: + 1024 when that corner is free, else - 1024, else - 2048 (that one kept in 0..4095, the other two not).
- V: it always reads the low half of the byte, at every viewing angle; BattleCamera_TurnForTile takes the high half above 375.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Referenced by

- Called by: [EffectCamera_SetAnglesTarget](EffectCamera_SetAnglesTarget.md)

## Notes

Name is ours (was sub_140381B58).

## Open questions

None recorded.
