# StartingGearIsOneByte

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [UnitWork_PickStartingItem](../functions/UnitWork_PickStartingItem.md), [UnitWork_ApplyStartingEquipment](../functions/UnitWork_ApplyStartingEquipment.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The gear of a generated unit whose battle entry leaves a slot to the game is picked by UnitWork_PickStartingItem, whose answer is one byte: no item past 255 can be picked, and 254 is 'none'.

## Behavior

- V (code read): the arguments are the unit's record, the slot kind (0x80 weapon, 0x40 shield, 0x20 head, 0x10 body, 0x08 accessory), the weapon flags asked for and a category (0 any).
- V (code read): the second weapon is the call that returns to 0x140277750; the shield's returns to 0x14027776E.

## Open questions

None recorded.
