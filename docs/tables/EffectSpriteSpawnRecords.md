# EffectSpriteSpawnRecords

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable
- **Address:** `0x1408F2630`
- **Rows:** 17 rows of 46 bytes
- **Keyed by:** effect sprite group 0..16
- **Read by:** [EffectSprites_Spawn](../functions/EffectSprites_Spawn.md), [EffectSequence_HitFlashSprites](../functions/EffectSequence_HitFlashSprites.md), [EffectObject_InitMotion](../functions/EffectObject_InitMotion.md), [EffectGroup_UpdateChildren](../functions/EffectGroup_UpdateChildren.md)
- **Row layout:** [EffectSpriteSpawnRecordsRow](../structs/EffectSpriteSpawnRecordsRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One record per effect sprite group: the frame script each sprite plays, the frame window, live limit and count, and where the sprites start, fly, fall and how long they live. Verdict: designer-data.

## Behavior

- V: EffectSprites_Spawn tests the effect frame against bytes +2 and +3, the live count against +4 and creates +42 sprites; EffectSequence_HitFlashSprites spawns groups 0 and 1 directly
- I: the sequence handlers spawn groups 3..8, 10, 11, 14, 15 and 16 (the EffectSequence_SpawnGroupN names; each call computes its group from a register, not checked one by one)
- V: rows 12..16 have the same shape as rows 0..11, and the highest group of a handler name is 16
- V: EffectObject_InitMotion reads +6..+41 and +44 / +45 (the motion fields of the row struct)
- V: the rows are the in-place table exe.battle.effect_sprite_spawn

## Notes

Our names. Tags: V. Bytes +1, +5 and +43 and the other bits of +6 / +8 are read by no code.

## Open questions

- ?: which effects use groups 2, 9, 12 and 13
