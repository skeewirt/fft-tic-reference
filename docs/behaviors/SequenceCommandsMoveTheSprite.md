# SequenceCommandsMoveTheSprite

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [BattleAnim_SelectMotion](../functions/BattleAnim_SelectMotion.md), [BattleAnim_StartMotion](../functions/BattleAnim_StartMotion.md), [g_SceneMovePrograms](../globals/g_SceneMovePrograms.md), [MoveProgram_ToTarget](../functions/MoveProgram_ToTarget.md), [MoveProgram_Fall](../functions/MoveProgram_Fall.md), [MoveProgram_HopHome](../functions/MoveProgram_HopHome.md), [MoveProgram_Rise](../functions/MoveProgram_Rise.md), [MoveProgram_RiseWithSound](../functions/MoveProgram_RiseWithSound.md), [SceneUnit_MoveAlongFacing](../functions/SceneUnit_MoveAlongFacing.md), [SceneUnit_StartAfterimage](../functions/SceneUnit_StartAfterimage.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit's sprite sequence moves the sprite two ways: some commands shift it by fixed amounts from where it stands, and command 0xFF 0xC1 starts a movement program (g_SceneMovePrograms) that carries it to its action's target, drops it to the ground or arcs it back home, with the distances worked out from the tiles. The Jump landing is motion 118 (sequences 236 / 237): rise, move over the target in one frame, fall, hit, hop home.

## Behavior

- V (code read): in SceneUnit_StepSequence, command 0xFF 0xFA takes three signed bytes: the first is added to the scene unit's word +0x5C or +0x60 by the facing quadrant (facing word +0x7C & 0xC00: 0 subtracts from +0x5C, 0x400 adds to +0x60, 0x800 adds to +0x5C, 0xC00 subtracts from +0x60), the second is added to +0x5E, and the third is passed to SceneUnit_MoveAlongFacing. 0xFF 0xF9 adds two signed bytes to the words +0x64 and +0x66; 0xFF 0xCD / 0xCE / 0xD1 / 0xD2 move along the facing by -2 / -1 / +2 / +1.
- V (code read): 0xFF 0xC1 k n sets the scene unit's +0x93 = k + 2 (the program), +0x98 = n (its count) and +0x94 = 0 (its state); 0xFF 0xC0 d moves the read position by d - 2 bytes (d signed) while +0x93 is not 0 (waits for the program to end); 0xFF 0xBF starts the afterimage trail (SceneUnit_StartAfterimage), 0xFF 0xBE ends it; 0xFF 0xDE applies the hit to the action's targets at that frame when the scene unit's ability word (+0x1BC) is 0, 358, 367, 138..145, 213..215 or 394..413 (outside battle state 52); 0xFF 0xD4 plays the weapon's hit sound.
- V (code read): 0xFF 0xF2 a b starts sprite layer a with sequence b: the layer's 72-byte state is at the scene unit's +0x1F8 + 72 x a (the body is layer 0) and each layer reads its own sequence table (state +0x28). 0xFF 0xF6 n plays sound cue n - 1; 0xFF 0xE2 n sets the scene unit's word +0x1A.
- V (game data, read live): the sword swings (motions 64..66, sequences 128..133) start layer 1 with sequence 0, 2 or 4 (front) / 1, 3, 5 (back); layer 1 reads a table of its own (image + 0xD383D0 for the unit read), whose sequence 2 is a blade swing that in turn starts layer 2 (0xFF 0xF2 02 03). I: layer 1 is the weapon sprite, layer 2 the slash streak.
- V (seen live 2026-11-30): a test sequence that dashes to the target (program 8), then runs the level sword swing's body frames with 0xFF 0xE2 11 and 0xFF 0xF2 01 02, the hit and the hop home (program 16) drew the unit raising its sword beside the target and swinging it with a white slash; the hit landed (57 -> 51 HP).
- V (code read): BattleAnim_StartMotion(m) and BattleAnim_SelectMotion (for a motion byte m above 1) store m + 1 at the scene unit's +0x10; the sequence run is 2 x m, plus 1 when the unit is seen from behind (the record above; seen live: motion 118 ran sequence 236).
- V (game data, read live from a unit's sequence table +0x220): sequence 236 is ff c1 0f 08 (program 17, rise), ff c0 fe, ff c1 06 01 (program 8, to the target in one frame, height kept), ff c0 fe, ff f6 1c, ff c1 0b 08 (program 13, fall), ff c0 fe, ff de (the hit), ff d4 01 (hit sound), ff c1 0e 0a (program 16, hop home), ff c0 fe, ff ff, with pose frames between; 237 is the same with back-view frames. Sequence 238 (motion 119) has no movement program.
- V (game data): motion byte 118 is used by the twelve Jump abilities (394..405) and by Pulverize (354); Pulverize also has an effect of its own (413), the Jumps none.
- V (seen live 2026-11-30, a Jump from tile (9, 15): to the empty tile (9, 12), write watches on the sprite's position): at the Jump command program 12 lifted the sprite from height -6 to -310 in place; at the landing program 17 did nothing (already up), program 8 put it over (9, 12) in one frame, program 13 dropped it to the ground there, program 16 arced it back to (9, 15) in 16 frames; the motion offsets +0x5C..+0x60 stayed 0 and the unit's own tile (+0x4F / +0x50) never changed.
- V (seen live 2026-11-30): with Throw Stone's motion byte (ability 148, not on the 0xFF 0xDE list, no effect file) set to 118 in memory, a unit standing on its tile rose to height -297 (program 17, 32 frames), was put over the first unit in the stone's line (program 8: x 266 -> 238, tile 9 -> 8), fell onto it (program 13) and hopped home (program 16); that unit still lost 2 HP. With Attack's motion byte set to 118 nothing flew: Attack plays the weapon motion (BattleAct_NoEffectStep).
- V (code read): a Jump request (sub_140281488, command kind 9) sets the charge counter to 50 / the unit's Speed and puts the unit in the Jumping state; the turn engine returns slot | 0x200 when that counter reaches 0 (phase 3), and the battle task then plays the landing.

## Open questions

? the movement programs 1..3, 5..7, 9..11, 14 and 15; ? which sequence starts program 12 at a Jump command; ? what 0xFF 0xF6 does.
