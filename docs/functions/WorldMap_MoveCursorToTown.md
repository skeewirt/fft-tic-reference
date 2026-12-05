# WorldMap_MoveCursorToTown

- **Address:** `0x1402D1778`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_MoveCursorToTown(int town, int force)`
- **Callers:** WorldMap_RunSettlementActions
- **Callees:** sub_14015BAC4, sub_14015D7AC, sub_14015C8C8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the world-map cursor to a town from a settlement action.

## Behavior

- V: on the shown map: sub_14015BAC4(agent, 0); if force or sub_14015D7AC(agent, town) allows it: sub_14015C8C8(agent, agent + 3324, town) and agent +2464 = 2, else agent +2464 = 1.
- V: pushes screen 50 with the record +0 = town.

## Referenced by

- Called by: [WorldMap_RunSettlementActions](WorldMap_RunSettlementActions.md)

## Open questions

None recorded.
