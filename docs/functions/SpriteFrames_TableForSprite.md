# SpriteFrames_TableForSprite

- **Address:** `0x140268E80`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char *SpriteFrames_TableForSprite(uint16_t sprite)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the body frame table of a sprite's frame group.

## Behavior

- V: the group is byte 0 of the sprite's row of tbl_SpriteLookAttributes: groups 0..4 give g_SpriteFrameTables + 3336 x group, 5 and more give g_SpriteFrameTableOther.

## Referenced by

- Called by: [SceneUnit_RunRebuild](SceneUnit_RunRebuild.md)
- Observed behaviours: [ASpriteFrameIsPiecesOfOneSheetPage](../behaviors/ASpriteFrameIsPiecesOfOneSheetPage.md), [UnitSpritesTakeTheirTablesByTwoKindNumbers](../behaviors/UnitSpritesTakeTheirTablesByTwoKindNumbers.md)

## Notes

Read whole in IDA (2026-12-02); was sub_140268E80. Group 0 is the type-1 human sheet layout.

## Open questions

None recorded.
