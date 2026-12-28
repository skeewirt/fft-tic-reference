# Unit_GetActionGateState

- **Address:** `0x14030DD1C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 __fastcall Unit_GetActionGateState(uint8_t *unit)`
- **Callers:** BTurn_IsUnitDone, BattleAction_ReleaseCharged, BattleCommand_BuildMenu, BattleCommand_BuildUnitList, BattleMenu_ConfirmRow, BattleMsg_UnitTurnScene, Formula_ReactionPrecheck and others
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a battle unit may act, react and evade where it stands: 0 yes, 1 it is kept from acting, 2 it stands in deep water.

## Behavior

- V: 1 when the unit has Disable (+0x65 bit 0x04) or +0x1B4 has bit 0x40.
- V: 0 when its tile (x +0x4F, y +0x50, level +0x51 bit 7) is less than 2 deep (tile byte +3, top three bits, below 0x40).
- V: on a deeper tile 0 as well when the unit has Float, Chicken or Toad (+0x63 & 0x46), one of the passives Waterwalking, Swim and Levitate (+0x9E & 0xC8), or +0x1B4 has bit 7.
- V: otherwise 2. Waterbreathing (+0x9E bit 0x10) is not among the passives tested, so its holder gets 2.
- V: BattleCommand_BuildMenu and BattleMenu_ConfirmRow show message 4099 for a 2; Formula_ReactionPrecheck returns the value, so a unit with 1 or 2 does not react; Formula_LoadEvadeBytes counts a weapon's evade only at 0.
- V: the AI does not call it for the tiles it plans to: Ai_BuildReachRows repeats the passive and Float tests and marks the unit as one that cannot act from deep water (byte 0x141873065).

## Referenced by

- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [BTurn_IsUnitDone](BTurn_IsUnitDone.md), [BattleAct_CheckUseAndPayMp](BattleAct_CheckUseAndPayMp.md), [BattleAction_ReleaseCharged](BattleAction_ReleaseCharged.md), [BattleCommand_BuildMenu](BattleCommand_BuildMenu.md), [BattleCommand_BuildUnitList](BattleCommand_BuildUnitList.md), [BattleMenu_BuildAbilityCommands](BattleMenu_BuildAbilityCommands.md), [BattleMenu_PageOfUnit](BattleMenu_PageOfUnit.md), [Formula_AdjustHitForTargetFlag](Formula_AdjustHitForTargetFlag.md), [Formula_LoadEvadeBytes](Formula_LoadEvadeBytes.md), [Formula_ReactionPrecheck](Formula_ReactionPrecheck.md), [Reaction_RollHitEvades](Reaction_RollHitEvades.md), [sub_14030B1A0](sub_14030B1A0.md), [sub_14030B278](sub_14030B278.md)

## Notes

Whole body read.

## Open questions

? what +0x1B4 bit 0x40 stands for in play.
