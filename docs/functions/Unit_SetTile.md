# Unit_SetTile

- **Address:** `0x14027192C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_SetTile(int slot, uint8_t x, uint8_t y, uint8_t layer, char facing)`
- **Callers:** BattleAct_NoEffectStep, SceneUnit_SwapPlaces (2), sub_140204CDC (2), sub_140204E84 (2), sub_140204A1C, sub_14020B614, sub_14020B90C (2), SceneUnit_RestartMotion (2), sub_140268F68, sub_140272F3C, sub_1401F128C (5), sub_1401F22D0, sub_1401FD0F8 (2), Battle_JoinUnitAndLoad
- **Callees:** Battle_IsTileOccupied

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a battle unit on a tile: writes its tile x, y, layer and facing and keeps a rider and its mount together.

## Behavior

- V: returns -1 and changes nothing when the tile's byte +6 (g_BattleTileTable entry of layer x 2048 + y x map width x 8 + x x 8) has bit 0x01 or 0x02.
- V: Battle_IsTileOccupied(x, y, layer, 0x80) names another unit standing there; then the unit's byte +0x1B4 becomes that slot + 0x80 and that unit's +0x1B4 becomes this slot + 0x40 (the pair is linked).
- V: before that, when the unit's +0x1B4 has no bit 0x40, it clears +0x1B4 and, when it was linked, the linked unit's +0x1B4 as well.
- V: writes +0x4F = x, +0x50 = y, +0x51 = facing & 0x0F with bit 7 = layer (bits 4..6 kept); the unit fields are reached as the absolute bytes 0x141853D2F, 0x141853D30, 0x141853D31 and 0x141853E94 (+0x1B4) indexed by slot x 512.
- V: when +0x1B4 has bit 0x40 (I: the unit carries a rider), the linked unit (+0x1B4 & 0x1F) gets the same tile, layer and facing.
- V: returns 0 on success.
- V (2026-12-26): it is the only function that writes a link into +0x1B4; the other writers (0x140270F93, 0x140275C11, 0x140275D03, 0x140275FB0) set it to 0.

## State touched

- Calls: [Battle_IsTileOccupied](Battle_IsTileOccupied.md)

## Referenced by

- Called by: [Deployment_DropHeldUnit](Deployment_DropHeldUnit.md), [SceneUnit_FaceToward](SceneUnit_FaceToward.md), [SceneUnit_PlaceUnseatedRider](SceneUnit_PlaceUnseatedRider.md), [SceneUnit_SwapPlaces](SceneUnit_SwapPlaces.md)
- Observed behaviours: [BattleUnitMountLinkByte](../behaviors/BattleUnitMountLinkByte.md), [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md), [SlotIndexCarriersAreBytesAndFiveBits](../behaviors/SlotIndexCarriersAreBytesAndFiveBits.md), [SomeUnitNumbersShareTheirByteWithFlags](../behaviors/SomeUnitNumbersShareTheirByteWithFlags.md), [TheMoveRangeListsSixteenOtherUnits](../behaviors/TheMoveRangeListsSixteenOtherUnits.md)

## Notes

Read whole in IDA (2026-11-30); was sub_14027192C. The unit record is g_BattleUnitTable + 512 x slot (the absolute bytes 0x141853D2F..0x141853D31 and 0x141853E94 indexed by slot x 512). I: the +0x1B4 link is the mount pairing the unit record names "mount" (bit 7 = riding, low 5 bits = the other slot).

## Open questions

? why the caller passes 0x80 as the fourth argument of Battle_IsTileOccupied.
