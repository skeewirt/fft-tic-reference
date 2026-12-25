# SceneUnit_StepKnockSlide

- **Address:** `0x1401FE94C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_StepKnockSlide(SceneUnit *unit)`
- **Callers:** sub_14020CC50
- **Callees:** sub_1401FD010, sub_1401FDC70, sub_1401FDD7C, sub_1401FD818, sub_1401FE424, sub_1401FBBF0, sub_1401FD0F8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One frame of a knocked back unit's slide along its list of steps.

## Behavior

- V: while a step runs (+0x8B not 0) the speed factor +0x44 becomes three quarters of itself, never below 0x1000, and the step's own routine moves the figure (level ground, a drop, a landing).
- V: between steps, with steps left (+0xA4 below +0xA8): takes the next byte of +0xA9, puts it at +0x128, adds 1 to the index, reads the two tiles and starts the step (sub_1401FBBF0, which sets the target tile one tile on and the level from bit 5).
- V: after the last step sub_1401FD0F8 writes the figure's tile into the battle record (Unit_SetTile) and sets the count to 0.

## Notes

Was sub_1401FE94C. The walk of a unit's own move (sub_1401FE59C) uses the same list and the same step bytes. Seen live: a list of one step stops one tile on even when the landing tile lies further.

## Open questions

None recorded.
