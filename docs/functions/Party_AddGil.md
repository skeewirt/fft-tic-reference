# Party_AddGil

- **Address:** `0x140284684`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `int Party_AddGil(int amount)`
- **Callers:** Inventory_AddWithOverflow, Inventory_SellOverflow, Poach_GiveResult, sub_1402C4980, sub_1402D5834, sub_1402D5854, sub_1402D5FE4, sub_1402D6E14, sub_1402EEE30, sub_14036B71C, sub_14036C874
- **Callees:** EventVar_Read, EventVar_Write

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds a signed amount to the party's gil (event variable 44), kept between 0 and 99,999,999; returns the new gil.

## Behavior

- V: gil = EventVar_Read(44) + amount; a negative result becomes 0, a result above 99,999,999 becomes 99,999,999 (mov eax, 5F5E0FFh at 0x1402846A2, a signed compare); EventVar_Write(44, gil) (which caps again).

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [EventVar_Write](EventVar_Write.md)

## Referenced by

- Called by: [Guild_ScreenAction](Guild_ScreenAction.md), [Inventory_AddWithOverflow](Inventory_AddWithOverflow.md), [Inventory_SellOverflow](Inventory_SellOverflow.md), [Poach_GiveResult](Poach_GiveResult.md), [PoachersDen_OnCommand](PoachersDen_OnCommand.md), [sub_1402D5FE4](sub_1402D5FE4.md), [sub_1402D6E14](sub_1402D6E14.md)
- Observed behaviours: [ItemStackOfNinetyNineIsCheckedByEachCaller](../behaviors/ItemStackOfNinetyNineIsCheckedByEachCaller.md), [PartyGilIsCappedAtEveryWrite](../behaviors/PartyGilIsCappedAtEveryWrite.md)

## Notes

Read whole in IDA (2026-11-30). The overflow sale of a stack above 99 pays through it.

## Open questions

None recorded.
