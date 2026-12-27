# Unit_ListUsableAbilities

- **Address:** `0x14030DD8C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char *__fastcall Unit_ListUsableAbilities(unsigned int a1, unsigned __int8 a2, _WORD *a3, __int64 a4, unsigned __int8 *a5, int a6, __int64 a7, __int64 a8)`
- **Callers:** sub_140217630
- **Callees:** Skillset_GetAbility, AbilityAction_GetRecord, sub_14030DB88, sub_14030E2F0, sub_14030FFC4, __security_check_cookie
- **Proposed name:** (keep)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a unit's usable ability list for skillset a2 (ids plus cost, value, flag and availability arrays); sibling of Unit_ListLearnedSetAbilities.

## Behavior

- V: loops 16 skillset slots with Skillset_GetAbility(a2, slot); ids 1..0x16F take data from AbilityAction_GetRecord (byte 12 & 0x7F cost, byte 13 value halved when unit flag +153 is negative, byte 5 bits).
- V: ids 406..413 take the kind4 byte 0 as cost: the byte is read from byte_140789280 at offset id*2 - 0x32C (0x32C = 2*406), after a range check that subtracts 0x196 from the id and skips results above 7 (unsigned), at 0x14030DF77.
- V: the cost is halved or zeroed by unit status flags in byte +155 (bits 8 / 4) unless record byte 5 & 4; availability comes from sub_14030E2F0(unit, cost, ctx, 0).
- V: writes ids to a3 (0xFFFF terminated), cost to a5 and parallel arrays a4, a7, a8; returns the count.
- V (live 2026-11-10): at 0x14030DEA9 it reads the ability's action record (AbilityAction_GetRecord, then byte +6); an id with no action record (a Charge ability) faulted the scene task at 0x14030DEC4 and the game froze (behaviour AFaultInAGameTaskFreezesTheGame).

## State touched

- Calls: [Skillset_GetAbility](Skillset_GetAbility.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [sub_14030DB88](sub_14030DB88.md)

## Referenced by

- Called by: [sub_140217630](sub_140217630.md)
- Observed behaviours: [AbilityActionFlagBits](../behaviors/AbilityActionFlagBits.md), [BattleAbilityListsReadOnlySlots0To15](../behaviors/BattleAbilityListsReadOnlySlots0To15.md), [TurnOrderListsAreCopiedNotShared](../behaviors/TurnOrderListsAreCopiedNotShared.md)
- Reads tables: [AbilityKind4_Charge](../tables/AbilityKind4_Charge.md)

## Notes

Named 2026-12-10 (before: sub_14030DD8C; the name is ours).

## Open questions

?
