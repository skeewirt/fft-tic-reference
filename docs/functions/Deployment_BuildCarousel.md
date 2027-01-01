# Deployment_BuildCarousel

- **Address:** `0x1401F0C44`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Deployment_BuildCarousel(uint32_t *state)`
- **Callers:** sub_1401EF0D8
- **Callees:** Inventory_RebuildOrders, EventVar_Read, SortieConfirm_GetRow, Deployment_ClampCarousel, Deployment_FillCarouselCards

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rebuilds the party list of the deployment screen and writes the carousel's 54 entries.

## Behavior

- V: party record 0 comes first, the others in the party list's order; when the battle's entry key has a sortie confirm row of kind 3 the list order is kept as it is.
- V: an entry is the record, the party unit word +10 and the party unit byte +372.
- V: unused entries get record -1.
- V: the state of the deployment screen is an object of 0xBC0 bytes on the heap, its pointer at 0x143CDA740; its list of units starts at +0x49C, 12 bytes each, with room for 50.
- V: sub_140147B10 draws the row of dots under the list: 50 pictures (pointers from +0x180 of its object), the lit ones between its third and fourth argument; an index above 49 in the second lights none.

## State touched

- Calls: [Inventory_RebuildOrders](Inventory_RebuildOrders.md), [EventVar_Read](EventVar_Read.md), [SortieConfirm_GetRow](SortieConfirm_GetRow.md), [Deployment_ClampCarousel](Deployment_ClampCarousel.md), [Deployment_FillCarouselCards](Deployment_FillCarouselCards.md)

## Referenced by

- Called by: [sub_1401EF0D8](sub_1401EF0D8.md)

## Open questions

None recorded.
