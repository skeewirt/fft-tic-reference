# SceneUnitDrawFlagBits

- **Kind:** registry
- **Area:** [Battle](../areas/battle.md)
- **Resolved by:** [SceneUnit_UpdateMotion](../functions/SceneUnit_UpdateMotion.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The bits of the scene unit's draw flag word (SceneUnitSlot +0x18). The word is built at each motion start from the facing mirror table, so every bit set by that table (not only bits 1 and 2) reaches the drawer; only bits 0, 1, 2, 5 and 6 are read.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="semitransparentnoshade"></a>0 | `SemiTransparentNoShade` |  | V | Sets bit 1 of every piece's primitive code byte (0x2C becomes 0x2E) and skips the per-piece shading pass; UnitSprite_DepthSort tests it too (0x14026DACD). |
| <a id="mirrorx"></a>1 | `MirrorX` |  | V | Negates each piece's x and width (xor with the piece's own flip byte). |
| <a id="flipy"></a>2 | `FlipY` |  | V | Negates each piece's y and height; UnitSprite_DepthSort takes the negated height offset (0x14026DBA5). |
| <a id="notreadbit3"></a>3 | `NotReadBit3` |  | V | Read by no code (coverage in the behaviour list). |
| <a id="notreadbit4"></a>4 | `NotReadBit4` |  | V | Read by no code. |
| <a id="pagebit5"></a>5 | `PageBit5` |  | V | ORed (with bit 6) into every piece's page word. |
| <a id="pagebit6"></a>6 | `PageBit6` |  | V | ORed (with bit 5) into every piece's page word. |
| <a id="notreadbits7to15"></a>7 | `NotReadBits7To15` |  | V | Bits 7..15 are read by no code: set from the table they stay on the unit until a writer stores 0, with no effect. |

## Behavior

- V: the drawer (sub_140260CF0) receives the word xor byte +341 of the unit (SceneUnit_Draw 0x14026D2D6), the linked unit's word without the xor (0x14026D4F8), or (+0x18 ^ +341) & 0xFF9E | 1 from SceneUnit_DrawExtraCopies; SceneUnit_UpdateMotion clears only bits 1 and 2 (AND 0xFFF9) before ORing the table word in.
- V: other writers: SceneUnit_ApplyStatusVisuals rewrites bit 0 (and clears 0x60 when it sets it); SceneUnit_ResetAndQueue4 and sub_140317FB8 clear 0x40 (and OR 0x21); sub_140318090 clears bit 0; a move program ORs 0x61; SceneUnit_ApplyFlagRow and SceneUnit_ApplyModeAndAction store 0 into the whole word.
- V: coverage for the unread bits: the 221 functions that take scene units, their 683 direct callees and the 97 second-level callees touching +0x18 / +0x19 were decompiled and searched; all 372 instructions in the code with a [reg+0x18] / [reg+0x19] operand and an immediate testing bits 3, 4 or 7..15 were traced (the test / and / bt sites belong to other records, the cmp sites compare whole values); no direct reference reaches the slot table's +0x18. No stock row of the mirror table sets a bit other than bit 1.

## Notes

Bit meanings are those of sub_140260CF0, the piece drawer called by SceneUnit_DrawList.

## Open questions

None recorded.
