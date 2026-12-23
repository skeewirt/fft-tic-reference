# WhatIsDrawnInFrontInABattle

- **Kind:** observed behaviour
- **Scope:** engine (battle drawing, Enhanced)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [UnitSprite_DepthSort](../functions/UnitSprite_DepthSort.md), [MapFace_BucketFromDepth](../functions/MapFace_BucketFromDepth.md), [sub_140311CB0](../functions/sub_140311CB0.md), [DrawList_Submit](../functions/DrawList_Submit.md), [CharaRenderer_Init](../functions/CharaRenderer_Init.md), [DrawMode_BuildShaderTable](../functions/DrawMode_BuildShaderTable.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Two things decide what covers what in a battle: the order the pictures are painted in (384 steps, from the back) and a depth buffer, which each kind of picture uses in its own way.

## Behavior

- V (code): the frame's drawing order is 384 lists of 16 bytes (qword_14186B048 for the effects, the same table at qword_140DE2BC8 +1769640), painted from 383 down to 0; a record is added at the head of its list.
- V (code): a unit's step is the depth of the near corner of its tile / 4 (UnitSprite_DepthSort), a map face's the mean depth of its corners / 4 (MapFace_BucketFromDepth, 12 to 380); a flying item's picture is always at step 4 with the HD renderer (sub_140311CB0), before nearly everything.
- V (code, table read live 2026-12-23): a unit's body (material 11) writes depth and is always painted, so what is painted later and tests depth can still cover it: map faces do. A held weapon (15) is the same with a bias of -150, so its depth counts as nearer than it is.
- V (seen live 2026-12-23, one picture with world corners behind a tree of the Siedge Weald): at step 4 it was drawn over the tree; at its own step with material 15 still over it; at its own step with material 11 the tree's leaves covered it, and in front of the tree it stayed whole. The same from the opposite camera angle.
- V (code; seen live 2026-12-23): a quad record's byte +68 names a row of nxd.DepthBias whose bias replaces its material's (DrawList_Submit; 0 = none named; row 1 has bias 0). With the HD renderer an item's flying picture takes it from its effect kind (RefinedPermanentVFX +8).
- V (seen live 2026-12-23): material 11 alone is about half as bright as 15: a unit's body is painted a second time with material 12, 13 or 14 for its light (sub_140260CF0 makes the copy), a held weapon is not.
- V (seen live 2026-12-23): a picture whose middle is at the height of the ground is swallowed by the ground.

## Notes

Our name. Materials are the draw modes of DrawMode_BuildShaderTable; the depth settings are the DepthStateRecord rows.

## Open questions

? the unit of the bias.
