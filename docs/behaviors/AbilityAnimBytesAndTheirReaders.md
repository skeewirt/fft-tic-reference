# AbilityAnimBytesAndTheirReaders

- **Kind:** observed behaviour
- **Scope:** engine (ability presentation table)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [AbilityAnim](../tables/AbilityAnim.md), [sub_140206C14](../functions/sub_140206C14.md), [BattleAnim_SetChargeMotion](../functions/BattleAnim_SetChargeMotion.md), [BattleAct_SetupEffect](../functions/BattleAct_SetupEffect.md), [BattleAct_EndStep](../functions/BattleAct_EndStep.md), [BattleAnim_SelectMotion](../functions/BattleAnim_SelectMotion.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which code reads the three bytes of an ability's presentation row: the charge / effect type, the motion and the text selector.

## Behavior

- V: byte +0 (the charge / effect type) is read at 0x140206C4D (BattleAct_SetChargeMotion) and 0x14026993F (BattleAnim_SetChargeMotion) and through the table address at 0x1402062CB (BattleAct_SetupEffect) and 0x140206F18 (sub_140206CE8).
- V: byte +1 (the motion) is read at 0x1402127F6 (sub_140210AF0), 0x1402699D6 (BattleAnim_SelectMotion) and through the address taken at 0x14020CE39 (sub_14020CC50).
- V: byte +2 (the text selector) is read only at 0x140205C87 (BattleAct_EndStep): a value of 6 plays a jingle, and any other non-zero value becomes a battle message id with 0x1800 added (0x140205CB4).
- V: all eight readers index by the scene object's effect word (word +0x142 or dword +0x18C) times 3.

## Open questions

None recorded.
