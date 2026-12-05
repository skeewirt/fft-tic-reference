# WorldMapRoadOpenOrClose

- **Kind:** flow
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a settlement condition entry opens or closes a world-map road: from the condition words to the road flag in the event variables.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 evaluate"></a>1 evaluate | [WorldMap_RunSettlementActions](../functions/WorldMap_RunSettlementActions.md) | V | Evaluates the current town's entries with mask 0x1F80; opcodes 32 / 33 leave the result bits 0x81 / 0x101 and the two towns as arguments. |
| <a id="2 find"></a>2 find | [WorldRoad_FindByTowns](../functions/WorldRoad_FindByTowns.md) | V | Finds the road between the two towns (either order) and copies its points and segment lengths. |
| <a id="3 start"></a>3 start | [WorldMap_StartRoadAnimation](../functions/WorldMap_StartRoadAnimation.md) | V | Starts the route growing on the shown map and pushes screen 53. |
| <a id="4 animate"></a>4 animate | [MenuCtl_Entry53](../functions/MenuCtl_Entry53.md) | V | Walks the segments forward (open) or back (close); writes event variable 556 + road = 0 at a close's start and 1 at an open's end. |

## Open questions

None recorded.
