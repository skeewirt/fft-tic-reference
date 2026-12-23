# TownMenu_BuildItems

- **Address:** `0x1403449B0`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `unsigned int TownMenu_BuildItems(unsigned int settlement, int *items)`
- **Callers:** WorldMap_ScreenInput, sub_1402D50E4, sub_140345FE4
- **Callees:** EventVar_Read, UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the town menu items of a settlement (Outfitter, Tavern, Warriors' Guild, Poachers' Den).

## Behavior

- V: settlement 22 is special: EventVar_Read(101) + 1 items numbered from 47341.
- V: else, when byte_140693533[4 * settlement] is 1: items 47197, 47198, 47199, and 47200 when event variable 144 is not 0 and the settlement's nxd row (table 0x34) has byte 50 set; returns the count (0 for a place without a town menu).
- V (2026-12-05): byte_140693533, byte +3 of the 4-byte settlement records (exe.town.settlement_menu, town_menu), decides the shop rows; byte +2 of the same record is the settlement's packed-block number used by the world-map menu. Seen live: town_menu 0 for Dorter (9) made 'Enter Settlement' open nothing; 1 restored the menu.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Referenced by

- Called by: [Tavern_Leave](Tavern_Leave.md), [WorldMap_ScreenInput](WorldMap_ScreenInput.md)
- Observed behaviours: [PoachersDenFirstVisit](../behaviors/PoachersDenFirstVisit.md), [SettlementShopsComeFromOneByte](../behaviors/SettlementShopsComeFromOneByte.md), [WorldMapPlacesAreKeptInFixedArrays](../behaviors/WorldMapPlacesAreKeptInFixedArrays.md)
- Reads tables: [TownMenuKindBySettlement](../tables/TownMenuKindBySettlement.md)

## Notes

Name is ours (was sub_1403449B0). The errand board is a tavern row, not a town menu item (BarTop_Setup).

## Open questions

None recorded.
