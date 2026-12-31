# Town_CountsForNotices

- **Address:** `0x1401DF5B4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool Town_CountsForNotices(int unused, int place)`
- **Callers:** Tavern_HasNewEntries, sub_14028B510, Errand_NotifyNew, TavernRumour_NotifyNew
- **Callees:** EventVar_Read, SettlementEvent_EvaluateConditions

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether what is new at a town (stock, rumours, errands) is told to the player.

## Behavior

- V: true for places 0 to 15 that are on the map (event variable 512 + place) and have been visited (615 + place), and where no story event waits (SettlementEvent_EvaluateConditions mask 8 is 0, or its event is 580).
- V: the callers ask it for places 0 to 14 (stock) or 0 to 42 (rumours, errands); past 15 it is always false.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [SettlementEvent_EvaluateConditions](SettlementEvent_EvaluateConditions.md)

## Referenced by

- Called by: [Errand_NotifyNew](Errand_NotifyNew.md), [TavernRumour_NotifyNew](TavernRumour_NotifyNew.md), [Tavern_HasNewEntries](Tavern_HasNewEntries.md)
- Observed behaviours: [TownNewsMessages](../behaviors/TownNewsMessages.md)

## Open questions

None recorded.
