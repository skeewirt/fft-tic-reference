# AUnitsNameIsReadToItsEndByte

- **Kind:** observed behaviour
- **Scope:** engine (battle unit records)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [CharaName_GetDisplayName](../functions/CharaName_GetDisplayName.md), [BattleUnitNames_WriteList](../functions/BattleUnitNames_WriteList.md), [UnitWork_SetNameKey](../functions/UnitWork_SetNameKey.md), [UnitWork_StoreToSaveSlot](../functions/UnitWork_StoreToSaveSlot.md), [Battle_RebuildUnitInPlace](../functions/Battle_RebuildUnitInPlace.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit record has 64 bytes for the unit's own name; the game shows at most 16 characters of it and copies the rest along.

## Behavior

- V: the screens and messages take it through CharaName_GetDisplayName, which reads to the byte 0. The old menus take 16 bytes: BattleUnitNames_WriteList, Battle_InitScene, sub_14022EFF4, and four copies of 16 bytes (sub_140226E44, sub_1402C4D1C, sub_1402DE564, sub_14033B420).
- V: the whole 64 bytes are copied, not read, by UnitWork_StoreToSaveSlot and UnitWork_CopySaveFields (save record +0xDC) and by Battle_RebuildUnitInPlace.
- V: a search over the code found no instruction that names a byte from +0x15C to +0x18B of a battle record by itself.

## Open questions

None recorded.
