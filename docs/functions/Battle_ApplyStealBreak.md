# Battle_ApplyStealBreak

- **Address:** `0x14030BF04`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool Battle_ApplyStealBreak(void)`
- **Callers:** Battle_ApplyActionResult
- **Callees:** Item_GetRecord, Inventory_ReturnItem, Unit_BuildInnateStatuses

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Carries out a steal or a break on the unit an action result is being applied to: empties each equipment word the result's slot mask names, gives a stolen piece to the caster's side, and rebuilds the unit's equipment.

## Behavior

- V: clears the two lists it fills (g_StealBreakItems and g_StealBreakReturns, seven dwords each) and returns 0 at once unless the result's flag word (+18) holds 0x10 (stolen) or 0x04 (broken).
- V: walks the seven equipment words of g_BattleActingUnit (+0x1A head, +0x1C body, +0x1E accessory, +0x20 right weapon, +0x22 right shield, +0x24 left weapon, +0x26 left shield) with the mask bits 0x80 >> k of the result's byte +27, the bits Action_PickTargetEquipment writes.
- V: a named word is taken only when it is not 0, not 255, below the item bound (261 in the stock code) and its item record's byte +3 has bit 0x01 clear; the word becomes 255 (empty).
- V: when the flag word holds 0x10 the piece goes to Inventory_ReturnItem(g_BattleCasterUnit, item), and the item and that call's return value go into g_StealBreakItems and g_StealBreakReturns at the slot's place (BattleMsg_Dispatch and BattleMsg_QueueTargetResults read them for the result messages).
- V: returns 0 when no word was taken; otherwise, outside a simulation (g_BattleSimulating 0), calls Unit_BuildInnateStatuses(unit, 0), so the unit's stats follow its equipment at once.
- V: when the mask is the right weapon (0x10) or the left weapon (0x04) and the unit has status 4 (byte +0x61 bit 0x08) with +397 not 0xFF and +417 equal to 8, it sets bit 0x08 of the result's byte +34; returns 1.
- I: the last test ends a charge that needs the weapon just taken (status 4 is Readying; +397 and +417 are read as the charge's ability and its kind, not checked further).
- I: Inventory_ReturnItem gives nothing to a caster whose byte +494 has 0x30 set and nothing during a simulation, so a piece an enemy takes is lost.

## State touched

- Calls: [Item_GetRecord](Item_GetRecord.md), [Inventory_ReturnItem](Inventory_ReturnItem.md), [Unit_BuildInnateStatuses](Unit_BuildInnateStatuses.md)
- Writes: [g_InventoryCounts](../globals/g_InventoryCounts.md)

## Notes

The name is ours (the database label was sub_14030BF04). Battle_ApplyActionResult calls it after the stat changes of the result.

## Open questions

? what +397 and +417 hold exactly in the charge test.
