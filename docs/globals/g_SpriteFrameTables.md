# g_SpriteFrameTables

- **Kind:** global
- **Address:** `0x140CFB770`
- **Type:** `battle presentation / animation`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

five body frame tables of 3336 bytes, one per frame group of the sprites (SpriteFrames_TableForSprite): a count and 416 record pointers, frame f at entry f + 1 and its water variant at entry f + 209 (SceneUnit_FrameRecord). The count (the first dword) is the number of frames of the sheet's base page: frames from it up are drawn from the attack page (SceneUnit_DrawFrame). Filled when a battle loads. Seen live 2026-12-02 in the type-1 human table (group 0): count 84, frames 84..181 the attack page, entries 182..207 all one unused record

## Referenced by

- Observed behaviours: [AFrameAngleTurnsTheWholeBody](../behaviors/AFrameAngleTurnsTheWholeBody.md), [ASpriteFrameIsPiecesOfOneSheetPage](../behaviors/ASpriteFrameIsPiecesOfOneSheetPage.md), [MonsterSheetsShareOneFrameLayout](../behaviors/MonsterSheetsShareOneFrameLayout.md), [UnitSpritesTakeTheirTablesByTwoKindNumbers](../behaviors/UnitSpritesTakeTheirTablesByTwoKindNumbers.md)

## Open questions

None recorded.
