# Errand_GetTownState

- **Address:** `0x140340F84`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `int Errand_GetTownState(int town)`
- **Callers:** Tavern_HasNewEntries, WorldMap_RefreshLocation, sub_1402D5754
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a town has an errand under way or a report waiting.

## Behavior

- V: walks g_ErrandActive (g_ErrandActiveCount entries of 9 bytes; byte +4 = the town): 2 at the first of the town with bit 4 of byte +0 set (its report waits), else 1 when the town has any, else 0.

## Referenced by

- Called by: [Tavern_HasNewEntries](Tavern_HasNewEntries.md), [WorldMap_RefreshLocation](WorldMap_RefreshLocation.md)
- Observed behaviours: [ErrandTownIsAByte](../behaviors/ErrandTownIsAByte.md)

## Open questions

None recorded.
