# AbilityActionFlagBits

- **Kind:** observed behaviour
- **Scope:** engine (ability action table)
- **Area:** [Ability data](../areas/ability-data.md)
- **Affects:** [AbilityActionRow](../structs/AbilityActionRow.md), [AbilityActionRecords](../tables/AbilityActionRecords.md), [AbilityActionWorking](../tables/AbilityActionWorking.md), [sub_14027F974](../functions/sub_14027F974.md), [BattleRange_MarkRing](../functions/BattleRange_MarkRing.md), [BattleRange_MarkArea](../functions/BattleRange_MarkArea.md), [BattleAction_GetRangeInfo](../functions/BattleAction_GetRangeInfo.md), [Reaction_PickOnHit](../functions/Reaction_PickOnHit.md), [Reaction_RollHitEvades](../functions/Reaction_RollHitEvades.md), [Unit_ListUsableAbilities](../functions/Unit_ListUsableAbilities.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What each bit of the four flag bytes (+3 to +6) of the ability action record does, with the place that tests it. 28 of the 32 bits have a use in the game's own rows; one more is set in rows and read by nothing; three are set in no row.

## Behavior

- V: byte +3 (aiming). 0x01 the user's own tile cannot be chosen (0x14027FACE). 0x02 with range 0 no tile is chosen at all (0x14027FF90). 0x04 or 0x20 the weapon in hand is kept for the formula, any other ability resolves with no weapon (mask 0x24 at 0x140309976 and in Battle_ResolveAction at 0x140309D79).
- V: byte +3, further: 0x08 the vertical tolerance (+2) also limits the chosen tile (0x14027FB8E). 0x10 only tiles in the user's row and column (0x14027FAD8). 0x20 the reach is the weapon's (0x14027FA9E). 0x40 and 0x80 leave only the user's own tile, through a loop that never moves on from the acting unit (0x14027FBEF); no stock row has them.
- V: byte +4 (area). 0x01 the user's tile is left out. 0x02 three lines from the user (toward the tile and to both sides), 0x04 one line. 0x08 each strike lands on a random tile of the area (0x140281CAD, BattleRange_PickRandomTile). 0x10 the aim stays on the tile, no choice between unit and tile (0x14027FFC9).
- V: byte +4, further: 0x20 the height band looks at the higher of two levels only (BattleRange_KeepHeightBand; no stock row has it). 0x40 only enemies in the area are hit, 0x80 only the user's side (BattleRange_FilterSides).
- V: byte +5. 0x01 the effect plays also when no unit is hit (0x140282124: without it the result's byte +0x12 is set to 1, which BattleAct_SetupEffect tests at 0x1402061F3). 0x02 the caster may speak the chant (0x14023864E). 0x04 charges as a performance, and the charge time is not shortened (sub_140281488). 0x08 a Golem on the target's side takes the damage (sub_1403067D0, sub_14030A11C).
- V: byte +5, further: 0x10 job 93 does not copy it (0x14030D26A). 0x20 refused under Silence (0x14028298E, 0x14030B231). 0x40 Arithmeticks may cast it (0x14030EAEF). 0x80 Reflect turns it back (Reaction_RollHitEvades, 0x14030B056).
- V: byte +6. 0x01 no reader: none of the callers of AbilityAction_GetRecord and none of the tests on the current-action copy (0x1407B079A) looks at it, though 58 stock rows set it. 0x02 the evade bytes count (Formula_EvadeRoll, 0x1403058AB). 0x04 and 0x08 listed only when unit byte +0x1B6 has 0x04 / 0x08 (0x14030DED2, 0x14030DEC4).
- V: byte +6, further: the reactions ask for a bit (Reaction_PickOnHit): 0x10 for 425 Vanish, 426 Vigilance, 427 Dragonheart, 429 Bravery Surge, 436 Counter Tackle, 442 Counter and 451 Shirahadori; 0x40 for 435 Magick Counter; 0x80 for 437 Nature's Wrath. 0x20 the action flies straight and hits the first unit in its way (0x140281C99, sub_140280170 with ProjectilePath_SolveStraight).

## Notes

Read bit by bit in every caller of AbilityAction_GetRecord (33), of Ability_GetAuxRecord (18) and in every test on the current-action copy, 2026-12-27.

## Open questions

None recorded.
