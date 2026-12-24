# Town_SetMarked

- **Address:** `0x1401DF558`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void Town_SetMarked(int unused, int place, bool shown)`
- **Callers:** MenuCtl_Entry54
- **Callees:** EventVar_Write, sub_1400FF6B8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a place on the world map or takes it off: the writer beside Town_IsMarked.

## Behavior

- V: place 47 (none) and 43 do nothing; places 0 to 42 write event variable 512 + place; 44, 45 and 46 set the story state's flag 1, 2 or 3 (sub_1400FF6B8); a number past 46 does nothing.
- V: its two calls are in MenuCtl_Entry54: 1 once the picture that opens has loaded, 0 at the end of a place that closes.

## State touched

- Calls: [EventVar_Write](EventVar_Write.md)

## Referenced by

- Called by: [MenuCtl_Entry54](MenuCtl_Entry54.md)
- Observed behaviours: [WorldMapPlacesAreKeptInFixedArrays](../behaviors/WorldMapPlacesAreKeptInFixedArrays.md)

## Open questions

None recorded.
