# Errand_IsAnnounced

- **Address:** `0x1402EDF58`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool Errand_IsAnnounced(int errand)`
- **Callers:** Errand_NotifyNew, Tavern_HasNewEntries
- **Callees:** Errand_LoadRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether a new errand is told to the player.

## Behavior

- V: loads the record of errand + 1 (Errand_LoadRecord) and returns true when bit 0x02 of its byte +34 is clear.

## State touched

- Calls: [Errand_LoadRecord](Errand_LoadRecord.md)

## Referenced by

- Called by: [Errand_NotifyNew](Errand_NotifyNew.md), [Tavern_HasNewEntries](Tavern_HasNewEntries.md)
- Observed behaviours: [TownNewsMessages](../behaviors/TownNewsMessages.md)

## Open questions

? what the bit says of the errand, and why the record of the next errand is read.
