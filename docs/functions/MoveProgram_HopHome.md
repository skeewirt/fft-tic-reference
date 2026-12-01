# MoveProgram_HopHome

- **Address:** `0x140318554`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MoveProgram_HopHome(void *scene)`
- **Callers:** sub_14026CAA4 (through g_SceneMovePrograms[16])
- **Callees:** sub_140262D14, MoveProgram_ArcVelocity, ClutFade_UnitSlot, sub_140262CAC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Movement program 16: hops a unit's sprite back to the centre of its own tile on a ballistic arc, then clears the Jumping visual.

## Behavior

- V: state 0: the home point is the centre of the scene unit's tile (+0x88 / +0x89) at its ground height (sub_140262D14); MoveProgram_ArcVelocity gives the velocity and the frame count; sets the sprite flags +0x18 |= 0x61 and +0x318 = 1 and calls ClutFade_UnitSlot(4, 1, slot, -31, -31, -31).
- V: states 1 and 2 move along the arc (x, z by the velocity, height by a speed that grows by g_SceneGravity each frame); with 4 frames left it calls ClutFade_UnitSlot(8, 1, slot, 0, 0, 0).
- V: state 3 lets the sprite fall until it reaches the ground, then snaps it to the tile centre, clears bit 0x200 of the flag dword +0x160 (btr bit 9) and bit 0x01 of the word +0x18, and ends the program.
- V (seen live 2026-11-30, a Jump to the empty tile (9, 12): from (9, 15)): z went 350 -> 434 (three tiles) by 5.25 a frame over 16 frames while the height rose from -12 to -33 and came back down to -6; the unit's own tile never changed.

## State touched

- Calls: [MoveProgram_ArcVelocity](MoveProgram_ArcVelocity.md), [ClutFade_UnitSlot](ClutFade_UnitSlot.md)

## Referenced by

- Observed behaviours: [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140318554. I: the two ClutFade_UnitSlot calls darken the sprite for the hop and restore it (not checked on screen).

## Open questions

None recorded.
