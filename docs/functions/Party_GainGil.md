# Party_GainGil

- **Address:** `0x14030CF38`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `int Party_GainGil(void *unit, int amount, unsigned short item)`
- **Callers:** Battle_ApplyActionResult, Inventory_ReturnItem
- **Callees:** Item_GetRecord, SceneVar_Read, SceneVar_Write

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds gil to the party for a unit on the player side: an amount, plus a quarter of an item's price when an item id is given.

## Behavior

- V: It does nothing and returns 0 while the dword at 0x14186AF80 (set around reaction and secondary actions) is nonzero, or when the unit's byte +5 has the team bits 0x30 (an enemy).
- V: When the item id is not 0 it reads the item's record and adds the price word (+8) shifted right by 2 (a quarter, rounded down) to the amount.
- V: It stores the total at +0x3528 of the object at 0x143CD9DC0 (the UI's last-item record).
- V: It reads scene variable 44 (the party's gil) through SceneVar_Read, adds the total, keeps the sum within 0..99,999,999 and writes it back with SceneVar_Write. It returns the total.
- V: Inventory_ReturnItem calls it with amount 0 and the item when the party already holds 99 of an item it gives back; Battle_ApplyActionResult calls it with the action's gil change (the signed word at +0x0E of the action block) and no item.

## State touched

- Calls: [Item_GetRecord](Item_GetRecord.md), [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md)
- Writes: [g_CharaRenderMgr](../globals/g_CharaRenderMgr.md)

## Referenced by

- Called by: [Inventory_ReturnItem](Inventory_ReturnItem.md)
- Observed behaviours: [PartyGilIsCappedAtEveryWrite](../behaviors/PartyGilIsCappedAtEveryWrite.md)

## Notes

V: the cap 0x5F5E0FF is the same 99,999,999 limit the gil display uses.

## Open questions

None recorded.
