# Unit_HasStatusGroup

- **Address:** `0x140278FA8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_HasStatusGroup(const void *unit, int group)`
- **Callers:** sub_140239294, sub_14027ADB8, sub_140282A7C, sub_140282BDC, BattleAction_ReleaseCharged, sub_14030AF88, Reaction_RollHitEvades, sub_14030C5A0, sub_14030CD08, sub_14030D1CC, sub_14030EE00, BTurn_StatusFlags, sub_14030FC00, sub_1403888D8, sub_140389554
- **Callees:** none found

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tests whether a unit carries any status of one of the ten party-wide status groups by ANDing its five status bytes against that group's five-byte mask.

## Behavior

- V: the second argument indexes the ten 5-byte masks at 0x1411A6A70; the mask stride is five bytes.
- V: the unit status bytes at +0x61, +0x62, +0x63, +0x64 and +0x65 are tested one at a time against the matching mask byte (the pointer is incremented from +0x61, so only +0x61 is an immediate).
- V: it returns 1 as soon as one byte shares a bit, and 0 after all five bytes.
- V: a group index outside 0..9 is not bounded by this body; the address arithmetic simply reads whatever follows the mask table.
- V: the masks are built once by Status_BuildFlagMasks; this function only reads them.
- I: group 3 is the Crystal/Stone/Chest/Stop/Sleep set used by the turn-start status check, and group 4 is the "can learn" test.
- V (read live 2026-12-21, a battle): the masks, a status id n being bit 0x80 >> n % 8 of byte n / 8:
  - group 0 (mask 0x60C5000000): Crystal, KO, Stone, Traitor, Vampire, Chest.
  - group 1 (mask 0x4041000000): Crystal, Traitor, Chest.
  - group 2 (mask 0x4001000000): Crystal, Chest.
  - group 3 (mask 0x4081000210): Crystal, Stone, Chest, Stop, Sleep.
  - group 4 (mask 0x64950E0214): Crystal, KO, Jumping, Stone, Confusion, Vampire, Chest, Berserk, Chicken, Toad, Stop,
    Sleep, Disable. Readying is not in it.
  - group 5 (mask 0x70D5060035): Crystal, KO, Undead, Stone, Traitor, Confusion, Vampire, Chest, Chicken, Toad, Charmed,
    Sleep, Disable, Doom.
  - group 6 (mask 0x70C5060021): Crystal, KO, Undead, Stone, Traitor, Vampire, Chest, Chicken, Toad, Charmed, Doom.
  - group 7 (mask 0x00381E023C): Blindness, Confusion, Silence, Invisibility, Berserk, Chicken, Toad, Stop, Charmed, Sleep,
    Immobilize, Disable.
  - group 8 (mask 0x74C1010000): Crystal, KO, Undead, Jumping, Stone, Traitor, Chest, Critical.
  - group 9 (mask 0x001008821D): Confusion, Berserk, Poison, Stop, Sleep, Immobilize, Disable, Doom.
- ?: what each group is used for, beyond the uses named above (the groups were read, their callers not all studied).

## State touched

- Reads: [g_StatusGroupMasks](../globals/g_StatusGroupMasks.md), [UnitWorkRecord](../structs/UnitWorkRecord.md)

## Referenced by

- Called by: [Ai_BuildTargetTileMasks](Ai_BuildTargetTileMasks.md), [Ai_TileAllowsChosenAction](Ai_TileAllowsChosenAction.md), [BattleAction_ReleaseCharged](BattleAction_ReleaseCharged.md), [BattleEventCond_Eval](BattleEventCond_Eval.md), [Battle_CheckOutcome](Battle_CheckOutcome.md), [Battle_IsTileOccupied](Battle_IsTileOccupied.md), [Battle_MoveRangeSetup](Battle_MoveRangeSetup.md), [Battle_PreviewUnitAction](Battle_PreviewUnitAction.md), [Formula_ReactionPrecheck](Formula_ReactionPrecheck.md), [Reaction_RollHitEvades](Reaction_RollHitEvades.md), [Unit_ApplyAfterMoveBonus](Unit_ApplyAfterMoveBonus.md), [Unit_IsMonsterSkillAt](Unit_IsMonsterSkillAt.md)
- Observed behaviours: [MountsAreTheChocoboJobRange](../behaviors/MountsAreTheChocoboJobRange.md)

## Notes

Head and whole body read (0x7C bytes, no unwind entry); the 17 call sites were counted from the image.

## Open questions

None recorded.
