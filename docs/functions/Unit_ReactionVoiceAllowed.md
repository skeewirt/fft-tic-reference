# Unit_ReactionVoiceAllowed

- **Address:** `0x1402178C0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool Unit_ReactionVoiceAllowed(uint8_t *unit, ..., int slot)`
- **Callers:** sub_1401FAEE8, sub_14020CC50, EffectScript_StartTimelinePhase, EffectScript_StartTargetPhase, sub_14031D010
- **Callees:** AbilityTable_GetRow, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_14026A508

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers a yes / no question about a unit's reaction voice line by the rule row of its current ability.

## Behavior

- V: gets the Ability row of the unit's current ability (unit word +322), reads row +0x38 (column ability_reaction_voice_type) as a key of AbilityReactionVoiceType (nxd 330, cache qword_143CDA2C8), copies that row's 11 dwords (+4..+0x2C) and switches on the dword picked by the third argument.
- V: rule value 0 -> true; 1 -> false; 2 -> sub_14026A508(unit); 3 -> not sub_14026A508(unit); 4 -> a once-per-unit gate in byte_141873180 indexed by the unit (+8) or by the other unit (+8 of the second argument); other values -> true.
- V: returns false when a row is missing.
- M: the Ability column holds 0 on 486 rows, 2 on 21 rows and 3 on 5 rows; the rule table has rows 0..3.
- V: the row's dword +0 is never read; the dwords +4..+0x2C are copied one by one (0x14021798E, 0x140217995, 0x14021799C, 0x1402179A3, 0x1402179AA, 0x1402179B1, 0x1402179B8, 0x1402179BF, 0x1402179C6, 0x1402179CD, 0x1402179D4) into an 11-dword local array and the dword picked by the index argument is selected at 0x1402179DB (columns voice_rule_0..voice_rule_10).
- V: indices passed by the callers: sub_1401FAEE8 -> 5; sub_14020CC50 -> 6; EffectScript_StartTimelinePhase -> 7 or 8, and 0 or 1 at another call; EffectScript_StartTargetPhase -> 9, 10, 2 and 3; EffectScript_OpRunTargetTimeline -> a variable.
- V: the once-per-unit gate (rule value 4) tests the first unit for the indices 0, 2, 7 and 9 and the second unit for 1, 3, 4, 8 and 10.
- ?: which situation each index stands for in the calling scene was not identified.
- V (2026-12-26): the once-an-action flags (0x141873180, cleared by Effect_SelectForAbility) are 16: for drawing slots 16 and up the answer of rule 4 is always no.

## State touched

- Calls: [AbilityTable_GetRow](AbilityTable_GetRow.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [sub_14026A508](sub_14026A508.md)

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md), [EffectScript_StartTargetPhase](EffectScript_StartTargetPhase.md), [EffectScript_StartTimelinePhase](EffectScript_StartTimelinePhase.md), [SceneUnit_LandWeaponStrike](SceneUnit_LandWeaponStrike.md)

## Open questions

? what sub_14026A508 tests and which reaction each of the 11 slots is.
