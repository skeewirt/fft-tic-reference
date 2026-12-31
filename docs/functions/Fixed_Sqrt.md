# Fixed_Sqrt

- **Address:** `0x1402746E8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Fixed_Sqrt(int value)`
- **Callers:** MoveProgram_Rise, MoveProgram_RiseWithSound, MoveProgram_ArcVelocity and the walk step code
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Square root of a 20.12 fixed-point number, in 20.12 fixed point.

## Behavior

- V: returns 0 for a value of 0 or less; otherwise sqrtf(value / 4096) x 4096, truncated.

## Referenced by

- Called by: [Ai_SolveArcs](Ai_SolveArcs.md), [Ai_TryTargetTile](Ai_TryTargetTile.md), [EffectSequence_ItemFlight](EffectSequence_ItemFlight.md), [EffectSequence_ProjectileFlight](EffectSequence_ProjectileFlight.md), [MoveProgram_ArcVelocity](MoveProgram_ArcVelocity.md), [MoveProgram_Rise](MoveProgram_Rise.md), [MoveProgram_RiseWithSound](MoveProgram_RiseWithSound.md), [ProjectilePath_SolveStraight](ProjectilePath_SolveStraight.md), [WorldRoad_FindByTowns](WorldRoad_FindByTowns.md)

## Notes

Read whole in IDA (2026-11-30); was sub_1402746E8.

## Open questions

None recorded.
