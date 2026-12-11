# WeaponAttackStrikes

- **Kind:** observed behaviour
- **Scope:** engine (a weapon attack's strikes: count, weapon, loop, Doublehand)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattlePreview_BuildAction](../functions/BattlePreview_BuildAction.md), [BattleAction_ReleaseCharged](../functions/BattleAction_ReleaseCharged.md), [Action_SetWeaponItem](../functions/Action_SetWeaponItem.md), [Battle_ResolveAction](../functions/Battle_ResolveAction.md), [BattleAct_BuildResult](../functions/BattleAct_BuildResult.md), [BattleAct_Step](../functions/BattleAct_Step.md), [BattleAct_EndStep](../functions/BattleAct_EndStep.md), [Formula_37_RendEquipment](../functions/Formula_37_RendEquipment.md), [Unit_LoadEquipmentAndEvade](../functions/Unit_LoadEquipmentAndEvade.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the battle counts and runs the strikes of a weapon attack: a strike block at 0x1407B0760 (+2 the count, +3 the strike index, +4 / +6 the right / left weapon) set when the action is built, one strike per BattleAct_Step while the actor's 'more strikes' byte is set, the weapon of strike i read from the block, Doublehand decided from the one pair of hands.

## Behavior

- V: BattlePreview_BuildAction (every action: BattleAct_BeginAction, reactions, charged releases, secondary actions) sets the count to 1 and the weapons to the unit's +0x20 / +0x24 (an empty right hand takes the left weapon); a weapon attack (command kind 8 or 10 through g_CommandKind, or an ability whose action record byte +3 has 0x20; never kind 9) gets 2 when both hands hold weapons, or both are empty, and the unit's byte +154 has 0x01 (Dual Wield); multi-hit abilities set their own count (formulas 30 / 31 random, 94 record +9 + 1, 106 four). A unit with +99 bit 0x02 or +6 bit 0x20 strikes with no weapon.
- V: the weapon of a strike, in Action_SetWeaponItem and Battle_ResolveAction alike: count 2 or less, +4 for index 0 and +6 after; above 2, +4 for every strike.
- V: BattleAct_BuildResult raises the index after each strike and sets the result's 'more strikes' byte (+24 of the result record, the actor object's +0x1C0) while index < count; BattleAction_Kickoff then counts the strike (actor +0x1D3) and runs BattleAct_Step again.
- V: BattleAct_EndStep clears 'more strikes' when the actor's byte +0x15C has 0x04.
- V (tested live 2026-12-11): the loop follows the block's count: with the count written to 2 for a unit holding one weapon, a second strike ran with the weapon named in the block (231 then 297 damage, the second weapon's power); a counter by the target ended the attack after its first strike.
- V: Doublehand (Battle_ResolveAction): the formula block's byte +12 is set when the weapon record's byte +1 has 0x04, the unit's +154 has 0x02 and a whole hand is empty (right weapon and right shield +0x20 / +0x22, or left weapon and left shield +0x24 / +0x26).
- V: the save record's 7 item words (+14..+27: head, body, accessory, right weapon, right shield, left weapon, left shield) are the battle unit's +0x1A..+0x27 (UnitWork_CopySaveFields); the menus' write-back sorts a hand's item into the shield word when its category (Item_GetRecord +5) is 19, else the weapon word.

## Open questions

? what the actor's byte +0x15C bit 0x04 marks (seen with a counter); ? what BattleAction_ReleaseCharged and sub_1402826B0 set the count to.
