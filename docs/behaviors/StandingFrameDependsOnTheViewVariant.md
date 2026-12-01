# StandingFrameDependsOnTheViewVariant

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SceneUnitSlot](../structs/SceneUnitSlot.md), [SpriteMotionByKind](../tables/SpriteMotionByKind.md), [BattleAnim_StartMotion](../functions/BattleAnim_StartMotion.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A battle unit's sprite runs one sequence at a time (scene unit +0x1FC: motion x 2, plus 1 when the unit is seen from behind). When a sequence ends on its return command, the frame the unit stands on comes from SpriteMotionByKind: row A for an odd sequence, row B for an even one, indexed by the sprite's kind.

## Behavior

- V (code read): SceneUnit_StepSequence (0x14026B310) is the interpreter: it reads the command bytes of sequence +0x1FC from the unit's sequence table (+0x220; ids 500..563 and 600..663 from two shared tables), 0xFF-prefixed commands move the sprite or jump in the sequence; a frame command calls SceneUnit_DrawFrame (0x14026AE1C, draw frame r8 of the sprite) and stores the position (+0x1FE), the wait (+0x202) and the sequence (+0x1FC).
- V (code read): its return command shows frame SpriteMotionByKind[kind] when the sequence number is odd and the row at 0x140673840 when it is even (kind = byte 0 of the sprite's attribute row), clears the offsets and ends the sequence.
- V (code read): SceneUnit_RestartMotion (0x14020BC10) restarts a unit's current motion: BattleAnim_StartMotion(sequence >> 1, facing).
- V (seen live 2026-11-30, a random battle at Zeklaus Desert): an enemy Jura Aevis seen from behind repeated a wing swing while it stood (sequences 7, later 13), before and after its own turns and after a reload; turned to face the camera (sequence 12) it stood still; the other Jura Aevis, seen from the front, stood still. Its record held no status; the attribute row (03 03 01 24) and SpriteMotionByKind held the game's values.
- V (seen live): standing facing the camera, the bird's sequence still drew frames 2, 8 and 9 in turn (about 1,000 frame calls in a few minutes).

## Open questions

? whether the wing swing seen from behind is the sprite's own back-view standing art (not compared with an unchanged game); the sequence commands read so far: SequenceCommandsMoveTheSprite.
