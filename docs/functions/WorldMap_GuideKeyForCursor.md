# WorldMap_GuideKeyForCursor

- **Address:** `0x14015B970`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int WorldMap_GuideKeyForCursor(int location)`
- **Callers:** sub_140157580, WorldMapAgent_SetState, sub_140157CD4, sub_14015CF00 (all pass the key to UIGuide_Set)
- **Callees:** SettlementEvent_EvaluateConditions, UserSituation_IsMet, UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the UIButtonGuide key of the world map footer for the location under the cursor.

## Behavior

- V: a location above 47: 3022 / 3019 (situation 1100 met / not met).
- V: not Ramza's location (dword_140D493E8): 3020 when the location's state (agent +536 + 24 x location) is 1 or 2, else 3023 / 3021. Location 22: 3013 ('Enter Midlight's Deep').
- V: Ramza's location: the cached state (agent +3340; 3 = recompute) is recomputed with SettlementEvent_EvaluateConditions(location, 8): an event waiting (not 580) -> state 1 when the event's EventId row is missing or its +0x28 (no_story_prompt) is 0, else 2; no event -> 0.
- V: state 1 -> 3014 ('Progress Story'). Then: the location's state 0 -> 3009 ('Enter Settlement'); 1 -> 3018 ('Search for Enemies'); 2 -> 3012; other -> 3009; state 2 -> 3009; situation 1100 met -> 3016.

## State touched

- Calls: [SettlementEvent_EvaluateConditions](SettlementEvent_EvaluateConditions.md), [UserSituation_IsMet](UserSituation_IsMet.md), [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Referenced by

- Observed behaviours: [EventIdFlagColumns](../behaviors/EventIdFlagColumns.md)
- Resolves registries: [WorldMapFooterGuideKeys](../registries/WorldMapFooterGuideKeys.md)

## Notes

The EventId row is read through the UITable lookup (UITable_GetRowByKey); the codes 0x80, 0x200 and so on of the neighbouring sheets are the result bits tested by the callers.

## Open questions

None recorded.
