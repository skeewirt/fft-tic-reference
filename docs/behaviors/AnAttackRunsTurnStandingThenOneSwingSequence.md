# AnAttackRunsTurnStandingThenOneSwingSequence

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SceneUnitSlot](../structs/SceneUnitSlot.md), [SceneUnit_StepSequence](../functions/SceneUnit_StepSequence.md), [GameTasks_RunFrameSteps](../functions/GameTasks_RunFrameSteps.md), [GlobalWork_GetSpeedMultiplier](../functions/GlobalWork_GetSpeedMultiplier.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Traced every 2 ms on a human unit with a sword (Ramza): an attack plays a standing loop that opens with turn frames (motion 1 or 2) for a few frames, then one swing sequence that holds the hit command 0xFF 0xDE 18 steps in and a 0xFF 0xD6 hold while the hit's effect plays; a move plays motion 12 for the whole walk; a hit taken loops motion 25; an evaded attack plays motion 24. The swing takes 1.0 s at normal speed and 0.18 s at fast-forward level 2.

## Behavior

- V (seen live 2026-12-13, 3 attacks and a counter-attack in a random battle): motion 2 (sequence 4 front / 5 back) showed for about 0.1 s, then the swing: motion 61 (sequence 123, seen from behind) on one attack, motion 62 (124 front, 125 behind) on the others; the facing word +0x7C turned toward the target with motion 2.
- V (game data, read live): sequences 2 and 4 are standing loops: frames 2, 1, 8, 7 (sequence 2) or 8, 7 (sequence 4) with wait 0, then the same frames as the standing sequences 6 / 7, ending in 0xFF 0xD5 (start over).
- V (game data, read live): sequence 123 is 9 frame entries (frames 141..145, waits 4, 8, 2, 2, 2, 14, 2, 2, 4) with 0xFF 0xCD / 0xD1 shifts, 0xFF 0xD4 0 (swing sound) after the second entry, 0xFF 0xDE (the hit) after the fifth, 0xFF 0xD4 1, and 0xFF 0xD6 0xFE after the seventh, then two entries and 0xFF 0xFF; 124 is the same with frames 92..99, 125 with frames 141..148. The hit lands 18 steps after the swing's first frame.
- V (seen live, normal speed): from the swing's first frame to its end 1.0 s; the read position moved past 0xFF 0xDE after 0.27 s; the 0xD6 hold kept the frame for 0.37 s; at fast-forward level 2 the whole swing took 0.18 s, the hold included.
- V (seen live, two moves): motion 12 (sequence 24 / 25) played from the first step to the last, the position words +0x4C / +0x4E / +0x50 moving every frame, then motion 3.
- V (seen live, game data): a hit taken plays motion 25 (sequence 50 front, 51 behind): frame 68 (or 69) twice with 0xFF 0xCC / 0xFF 0xD0 (height offset -1, +1), then 0xFF 0xD5, so it shakes until the game starts motion 3.
- V (seen live, game data): an enemy attack the unit evaded played motion 24 (sequence 48): frames 12 and 25 with 0xFF 0xF0 -2 / +2 (a step across the facing and back), then the unit's counter-attack swing (sequence 124). I: motion 24 is the evade sidestep.
- V (seen live 2026-12-13): a unit in Critical (status 23, 11 of 82 HP) shows motion 36 (sequence 72 front, 73 behind): a held single frame (read position 2, wait 0) from the start of its turn, again after its own attack and on the facing prompt; I: the low-HP kneel.
- V (seen live): the frame-step counter of the unit drawing pass runs once per displayed frame also at fast-forward: 121 drawn frames and 449 game steps in 2 s at speed x5 (HdLayer_BuildTextures called once a frame; steps summed from GlobalWork_GetSpeedMultiplier, whose argument is the GlobalWork object, null during boot).

## Open questions

? which weapons use motions 61 / 62 and which 64..66 (the sword swings of SequenceCommandsMoveTheSprite); ? why one attack played motion 61 and the others 62 (I: the target's height or side)
