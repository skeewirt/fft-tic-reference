# ThrustAndBlowBodies

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleUnit_BuildCursorRecord](../functions/BattleUnit_BuildCursorRecord.md), [sub_140280170](../functions/sub_140280170.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The body a blow or a thrust meets. `BattleUnit_BuildCursorRecord` gives a unit's foot (+5) and top (+6) in half steps: 6 tall, 4 as a Toad or a Chicken, 8 (6 when small) for two units on one tile. +3 bit 0x80 means nobody.

## Behavior

- V: nobody: an empty slot, a crystal, a chest and a KO'd unit; for a KO'd one the foot and the top are still written. A blow, a thrust or an arrow aimed at a KO'd unit's tile meets nobody; a straight shot (a gun, a crossbow) meets it, since it aims 12 above the tile.
- V: a thrust 2 tiles away: the ground and the units of the middle tile, on both levels, close the gap between the lower and the upper edge; when the aimed unit is not met, a unit on the middle tile whose body holds the middle height is the one hit.
- V: a blow or a thrust 1 tile away needs the two bodies to overlap within 2 half steps.

## Open questions

None recorded.
