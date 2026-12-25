# MonsterSheetsShareOneFrameLayout

- **Kind:** observed behaviour
- **Scope:** engine (monster sprite sheets and sequences)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SceneUnit_StepSequence](../functions/SceneUnit_StepSequence.md), [SceneUnit_UpdateMotion](../functions/SceneUnit_UpdateMotion.md), [SpriteLookAttributes](../tables/SpriteLookAttributes.md), [g_SpriteFrameTables](../globals/g_SpriteFrameTables.md), [g_SpriteSeqTables](../globals/g_SpriteSeqTables.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The monster sprite sheets (shapes such as the cat 137, bird 142, pig 143 and tree 144) share one frame file and, most of them, one sequence file: the same 208 frame slots and the same 4 x 4 action grid apply to every one of them, only the sheet art and palette differ.

## Behavior

- V (sprite attribute table): the shapes whose frame kind is 3 all use frame file row 3 = battle_mon_shp.bin. Most of them have sequence kind 3 and use sequence file row 3 = battle_mon_seq.bin (shapes 72, 93, 136, 137, 140 to 150, 152 to 154 and 168); six have sequence kind 5 and use battle_ruka_seq.bin with the same frame file (shapes 60, 62, 64, 67, 69 and 151). Shapes 141, 142 and 149 have the pose-remap flag set (the slot request draws pose 6 as 12 and 7 as 13; the preview motion is 6 instead of 3), which is a menu preview path, not the battle sequence.
- V (frame file battle_mon_shp.bin): base page count 29. Frame 0 is an 8 x 8 dot at sheet (0, 0) used as a blank frame; frames 1 to 28 are 48 x 48 cells on a 5 x 5 grid (columns and rows at 0, 48, 96, 144, 192 classic pixels) shifted by (-24, -39); frames 3, 6, 13 and 19 are horizontally mirrored copies of the cells of frames 2, 4, 12 and 18 (13 and 19 unused); the cell at (192, 192) is not used.
- V (attack page): frames 29 to 206 draw 56 x 56 cells on a 4 x 4 grid at x 0, 56, 112, 168 and y 256, 312, 368, 424, shifted by (-28, -44); the two middle cells of the bottom row (56, 424 and 112, 424) are used by no frame. Each drawn cell is shared by many frame numbers: for instance the cell at (0, 256) is frames 29, 43, 57, 73, 79, 91, 113, 127, 141, 157 and 193, so a sequence chooses a frame number for its place in the motion and its timing, not only for its picture.
- V (special frames): 48 x 48 frames on the attack page are frames 65 to 72 (cells at y 368, 432 and x 0, 48, 96, 176) and frames 155, 156 and 171 to 192 (cells on the 48-pixel grid at y 256 to 400). Only frames 65 to 72 (motions 97 and 98, Self-Destruct and Spark), 173 to 177 and 183 to 187 (motion 114) are drawn by sequences; the last two groups crop the 56-pixel grid art at a 48-pixel alignment. Frame 207 is an 8 x 8 dot at (0, 256).
- V (portrait): the HD sheet's sideways small portrait occupies classic (80, 456) to (128, 488) (HD sheet (160, 912) to (256, 976)), inside the unused bottom middle cells of the attack page; no frame record draws from it.
- V (sequence file battle_mon_seq.bin): header 120 and 194; sequences 0 to 237 exist and 238 to 255 are absent. Frames drawn by no sequence: 13, 19, 111, 147, 154, 155, 156, 169, 170, 171, 172, 178 to 182, 188 to 192 and 207.
- V (low motions): motions 3 to 5 and 6 to 8 are standing loops on the base-page frames (two cadence patterns, three speeds each); 12 to 14 and 15 to 17 are two walk cycles at three speeds; 21 is a four-frame turn (frames 2, 4, 6, 3 front and 4, 6, 3, 2 back, using the two mirrored cells); 24 is the evade step; 25 is the hit flinch loop (frames 17 and 23 with vertical shifts); 34 is a charging hold loop; 44 is the spell-cast motion (eloquent arms drawn with base-page frames 14, 15, 16, 20, 21 and 22).
- V (attack motions): motions 61 to 66 and 67 to 70 share the first attack cells (29 to 35 front, 36 to 42 back) with different hit sounds and holds; motion 76 (Throw) is the only one that uses blank frame 0 inside its body; motions 97 to 112 use frames 43 to 146 (the remaining 56 x 56 cells); motions 115 to 118 use frames 193 to 206 (the last 56 x 56 row).
- V (kind 5 sequence file battle_ruka_seq.bin): 178 sequences (0 to 177) draw only frames 0 to 42, the base page and the first row of the attack page.

## Notes

The same frame records are read by the menu renderer when it creates its preview tables (CharaRender_InitTargets calls the frame parser). The kind 3 shapes with sequence kind 5 are story characters drawn on this layout, not monsters.

## Open questions

? whether the 48 x 48 frame records 171 to 192 were laid out for a 48-pixel attack page in another build; ? what kind 3 shape 93 shows (its HD entry is -1 and its classic file is 45056 bytes).
