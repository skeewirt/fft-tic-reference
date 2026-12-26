# Battle_RebuildUnitInPlace

- **Address:** `0x14030ADE4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_RebuildUnitInPlace(uint8_t *unit)`
- **Callers:** SceneUnit_RunRebuild
- **Callees:** Unit_BuildFromRecord, Unit_ResolvePreviewShape, BattleVoice_AssignPatterns, Mem_CopyChecked

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns a battle unit into a Malboro (job 130) where it stands: the end of Malboro Spores.

## Behavior

- V: writes 0x82 to the unit's kind (+0x00, any monster) and job (+0x03) and builds the record again with Unit_BuildFromRecord (job 130, no spawn record).
- V: kept across the rebuild: the byte +0x02, the tile (+0x4F, +0x50), the facing and layer bits of +0x51, the 64 bytes at +0x14C and the byte +0x191.
- V: then the sprite shape (+0x18F) and palette (+0x190) come from Unit_ResolvePreviewShape, the 0xAD bytes from +0x9F are cleared, and BattleVoice_AssignPatterns gives the unit its voice patterns.
- V: before the change the unit's sex (+0x06: 0 male, 1 female, 2 other) is stored at the battle message object +16780 with a 1 at +16776.

## State touched

- Calls: [Unit_BuildFromRecord](Unit_BuildFromRecord.md), [Unit_ResolvePreviewShape](Unit_ResolvePreviewShape.md), [BattleVoice_AssignPatterns](BattleVoice_AssignPatterns.md), [Mem_CopyChecked](Mem_CopyChecked.md)
- Reads: [UnitWorkRecord](../structs/UnitWorkRecord.md)

## Referenced by

- Called by: [SceneUnit_RunRebuild](SceneUnit_RunRebuild.md)
- Observed behaviours: [AUnitsNameIsReadToItsEndByte](../behaviors/AUnitsNameIsReadToItsEndByte.md)

## Open questions

What the message object does with the stored sex.
