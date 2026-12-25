# ShotObstacles

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_CollectObstacleUnits](../functions/Ai_CollectObstacleUnits.md), [ProjectilePath_HitTest](../functions/ProjectilePath_HitTest.md), [SceneObject_GetLookHeightByUnitIndex](../functions/SceneObject_GetLookHeightByUnitIndex.md), [SpriteLookAttributes](../tables/SpriteLookAttributes.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which units stop a shot. `Ai_CollectObstacleUnits` lists every unit but the ones given with its point and its height, for the action, its preview and the enemy AI alike; `ProjectilePath_HitTest` tests each point of the way against the map and that list.

## Behavior

- V: a standing unit of any side blocks from its feet up to its look's height (12 a map step; 36 for nearly every look), less than 8 units from its tile's middle on both axes (a tile is 28 wide).
- V: the height is the look's for a Toad and a Chicken too; it is 0 for a KO'd unit whose picture lies, a crystal and a chest, and a unit of height 0 never blocks.
- V: left out of the list: empty slots, units in the air of a Jump, a ridden mount (+0x1B4 bit 0x40).
- V: the list is a count, unit indexes (bytes from +4), points of four words (from +0x1C) and heights (dwords from +0xC4), in the move range's scratch block.

## Open questions

None recorded.
