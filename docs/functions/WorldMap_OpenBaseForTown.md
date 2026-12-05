# WorldMap_OpenBaseForTown

- **Address:** `0x1402D1CD8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_OpenBaseForTown(int town, int flag)`
- **Callers:** WorldMap_RunSettlementActions
- **Callees:** WorldMapBaseScreen_Open

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the base screen of a town from a settlement action.

## Behavior

- V: pushes screen 54 (MenuCtl_Entry54) with the record (town, flag, 16, 1); on the shown map it calls WorldMapBaseScreen_Open with (flag == 0).

## State touched

- Calls: [WorldMapBaseScreen_Open](WorldMapBaseScreen_Open.md)

## Referenced by

- Called by: [WorldMap_RunSettlementActions](WorldMap_RunSettlementActions.md)

## Open questions

None recorded.
