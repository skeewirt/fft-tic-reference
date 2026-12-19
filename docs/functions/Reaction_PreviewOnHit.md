# Reaction_PreviewOnHit

- **Address:** `0x14030B4F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool Reaction_PreviewOnHit(void)`
- **Callers:** Battle_UnitStatusFillAlt, sub_1402DF374
- **Callees:** Mem_CopyChecked, Unit_SetAbilityBit, Formula_ReactionPrecheck, Item_GetWeaponRecord, AbilityAction_GetRecord, Item_GetRecord, sub_14030B1A0, sub_14030B278, sub_14030B37C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Works out, for the battle status panel, whether the target (g_BattleActingUnit) would react to the previewed action and with what, on copies of the two units so nothing real changes.

## Behavior

- V: returns false at once while byte_142FEC552 is 0.
- V: copies the acting unit and the caster (512 bytes each) to the stack and points g_BattleActingUnit, g_BattleCasterUnit, g_BattleActionBlock and g_BattleCasterResult at the copies.
- V: sets the passive bit of the copy's equipped reaction word (+0x14) with Unit_SetAbilityBit, then runs Formula_ReactionPrecheck.
- V: then the same order of reaction bits as Reaction_PickOnHit (+0x94 0x10, 0x08, 0x04, 0x01, +0x95 0x80, 0x02, 0x01, +0x96 ...), each also needing the action's reaction flags; the first one that applies writes its ability id into the copy's result +16, an MP-based one taking g_AbilityMpCost.
- V: also tests +0x97 bits 0x04 (451), 0x02 (an item of kind 11 or 12), 0x20 (448, formula 42) and 0x08 (450, formula 99) before the reaction chain.
- V (earlier reading of the callee): sub_14030B278, which it calls at the end of the chain, reads the hand item words (+0x20, +0x24) and sets ability 0x1BF.
- V (whole body read 2026-12-14): the chain's branches write these ids into result +16: 422..439, 441, 442 and 444..446, plus 448, 450, 451 and 452 from the +0x97 tests. The chain is followed by sub_14030B278 and sub_14030B37C. sub_14030B278 writes 447 (Parry) when +0x97 bit 0x40 is set, the unit can act, the formula is one of a list (1, 2, 5, 6, 37..40, 43..49, 55, 77, 79, 80, 99), and a hand item's record byte 3 has bit 0x80 together with the action's matching evade byte. sub_14030B37C tests +0x97 bit 0x10 against its own formula list. No branch tests the bits of 440 (+0x96 0x20) or 443 (+0x96 0x04), so with one of those as the only reaction the preview returns false.
- V: it returns true when result +16 is non-zero after the chain and the two tail calls, and false when Formula_ReactionPrecheck refuses. Both ways it restores g_BattleActingUnit, g_BattleCasterUnit, g_BattleActionBlock and g_BattleCasterResult.

## State touched

- Calls: [Mem_CopyChecked](Mem_CopyChecked.md), [Unit_SetAbilityBit](Unit_SetAbilityBit.md), [Formula_ReactionPrecheck](Formula_ReactionPrecheck.md), [Item_GetWeaponRecord](Item_GetWeaponRecord.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [Item_GetRecord](Item_GetRecord.md), [sub_14030B1A0](sub_14030B1A0.md), [sub_14030B278](sub_14030B278.md)

## Referenced by

- Called by: [Battle_UnitStatusFillAlt](Battle_UnitStatusFillAlt.md)
- Observed behaviours: [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md), [WeaponFormulaByteSingleValueTests](../behaviors/WeaponFormulaByteSingleValueTests.md)
- Reads tables: [CommandKind](../tables/CommandKind.md)

## Notes

Was sub_14030B4F0 (hand-written sheet replaced: it read the function as an auto-item path). The whole body was read (2026-12-14), with sub_14030B278 and sub_14030B37C.

## Open questions

? which reaction id sub_14030B37C writes (bit 0x10 of +0x97 suggests 449; its write was not read).
