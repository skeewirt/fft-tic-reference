# BattleAbilityListBuffersHold20Words

- **Kind:** observed behaviour
- **Scope:** engine (battle ability list callers)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_14027F270](../functions/sub_14027F270.md), [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md), [Unit_CommandHasUsable](../functions/Unit_CommandHasUsable.md), [BattleMenu_BuildCommandList](../functions/BattleMenu_BuildCommandList.md), [BattleMenuB_BuildCommandList](../functions/BattleMenuB_BuildCommandList.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Two callers of the battle ability list give it a word buffer of 40 bytes (19 entries and the 0xFFFF terminator), followed by another local, and byte side-arrays of 24; the list itself writes at most 16 entries and the terminator.

## Behavior

- V (frame layout): sub_14027F270 passes a 40-byte word array at frame +0xC0 with the next local at +0xE8, and four 24-byte arrays; Unit_ListArithmeticksSpells the same shape (40 bytes at +0xA8, next local at +0xD0).
- V (decompiled): Unit_CommandHasUsable passes a 144-byte array; BattleMenu_BuildCommandList and BattleMenuB_BuildCommandList pass a global object with the side arrays at +492 and +574 (I: room for far more than 24 words).
- V (decompiled): the callers that name a fixed set (0x11, 0x13, 0x14, 0x15, 6) give 32- to 40-byte word arrays.
- I: a list longer than 19 entries would overrun the two 40-byte buffers; at the stock 16 entries it fits.

## Open questions

None recorded.
