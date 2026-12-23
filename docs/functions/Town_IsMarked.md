# Town_IsMarked

- **Address:** `0x1401DF4F0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool Town_IsMarked(int town)`
- **Callers:** SettlementCond_TownNotMarked
- **Callees:** EventVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a town carries the 'marked' state that settlement opcode 42 tests.

## Behavior

- V: town 47 -> false; towns 0..42 -> event variable 512 + town != 0; 44 / 45 / 46 -> situation flag byte 1 / 2 / 3; 43 and others -> false.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md)

## Referenced by

- Called by: [SettlementCond_TownNotMarked](SettlementCond_TownNotMarked.md), [WorldMap_RefreshLocation](WorldMap_RefreshLocation.md)
- Observed behaviours: [WorldMapPlacesAreKeptInFixedArrays](../behaviors/WorldMapPlacesAreKeptInFixedArrays.md)

## Open questions

None recorded.
