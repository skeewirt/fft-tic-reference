# TurnList_FindChargeLanding

- **Address:** `0x14030E2F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int TurnList_FindChargeLanding(int unit, int chargeTime, const void *turnList, int flag)`
- **Callers:** Unit_ListLearnedSetAbilities, Unit_ListUsableAbilities, BTurn_PreviewAction
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells where in a turn list (the 40 four-byte entries TurnList_Build fills) an action of the given charge time would land: the index of the first entry it comes before, or -1 (0xFF) when none.

## Behavior

- V: the charge time is raised by one when g_BattleTurnPhasePrev is 9 and it is non-zero; it is compared as (time << 8) with each entry's word +2.
- V: an entry's byte +0 & 0x1F is its unit (31 ends the list); bit 0x40 of that byte is tested against the unit for ties.
- V: callers: the usable-ability list workers (Unit_ListLearnedSetAbilities, Unit_ListUsableAbilities) store the answer in their fourth byte list (the menu object's +738); BTurn_PreviewAction also calls it to fix up a turn list built in mode 3.

## Referenced by

- Called by: [Unit_ListLearnedSetAbilities](Unit_ListLearnedSetAbilities.md)

## Notes

Named 2026-12-11 (before: sub_14030E2F0; the name is ours).

## Open questions

None recorded.
