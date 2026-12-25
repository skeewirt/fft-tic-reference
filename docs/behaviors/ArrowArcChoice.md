# ArrowArcChoice

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [ProjectilePath_Solve](../functions/ProjectilePath_Solve.md), [Ai_SolveArcs](../functions/Ai_SolveArcs.md), [Ai_ArcPathClear](../functions/Ai_ArcPathClear.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a bow's shot chooses between its two arcs (`ProjectilePath_Solve`): the low one when it arrives, else the high one when that arrives, else by the side of the units the two meet (the shooter's +5 against the other's +0x1EE, bits 0x30).

## Behavior

- V: the low arc meets an enemy: that enemy is hit.
- V: the low arc meets an ally or the ground: the high arc meeting an enemy hits it; the high arc meeting the ground hits nobody.
- V: the low arc meets the ground and the high arc an ally: the low one, nobody is hit; both meet allies: the high arc's ally is hit.
- V: an arc is aimed at half the target's height, else three quarters, else its feet, whichever the launch speed and the ceiling (the target unit's tile height) allow first.
- V: with no unit on the aimed tile the solver gives no angles and both arcs take 45 degrees.
- V: the launch speed is fixed: 168 units (6 tiles) on level ground is the farthest an arrow flies, whatever the weapon's range says; a lower target adds to it.

## Open questions

None recorded.
