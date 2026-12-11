# NxdTablesLoadedButNeverFetched

- **Kind:** observed behaviour
- **Scope:** engine (nxd table registry)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [NxdRegistry_Find](../functions/NxdRegistry_Find.md), [UITable_GetRow](../functions/UITable_GetRow.md), [UITable_GetRowByKey](../functions/UITable_GetRowByKey.md), [UITable_GetRowByKeys](../functions/UITable_GetRowByKeys.md), [UITable_GetRowByIndex](../functions/UITable_GetRowByIndex.md), [UITable_GetRowCount](../functions/UITable_GetRowCount.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Sixteen of the tables the registry builds at start are never looked up by any code of the executable: their rows are loaded and then unused, so their columns have no effect on the game.

## Behavior

- V: the tables are present in the table index file the registry reads at start (root.nxl: table id, name, row count, kind), so the registry builds them. The ids and row counts: 221 BattleEventOpcode (40), 292 CharTacticalViewParam (6), 267 CursorMoveType (2), 89 DebugFIdSound (691), 212 DebugFidG2D (1285), 78 DebugMap (80), 110 DebugSceneSelectCategory (8), 262 FloorCursorSpeed (4), 324 ForwardEnabledType (3), 91 GameFlag (32), 261 Language (7), 129 LoadingSettings (11), 266 ScreenMode (3), 201 SeSystem (169), 135 TelemetryAchievementGrade (5), 313 UDSActivity (74).
- V: the only way to reach a table object is NxdRegistry_Find with its numeric id. All 723 call sites of that function were classified: 588 pass a literal id, 129 add a literal to a cache-global cookie, and 6 sit inside the six UI table wrappers, whose 222 call sites resolve to 65 ids; none of these ids is among the sixteen. The registry has no lookup by name (the names exist only in the index file), and the table array of the registry is walked only by the readiness check and the destructor, which read no row.
- V: every other occurrence of the sixteen numbers in the executable's code and data was checked and is something else (sizes, key codes, battle states, the event-number switch of the event carry-over routine, numeric arrays); no static id list is referenced by code.
- V: table 135 (TelemetryAchievementGrade) and table 313 (UDSActivity) have no code immediate equal to their id at all; the other fourteen numbers occur in code only as unrelated constants.
- I: the columns of these tables are dead data in this build.

## Notes

Evidence: a rebuild of the table reader index from the data side (every fetch route, the cache-cookie form, the wrappers, the registry and cache globals, static id data, table-name strings, and the index file).

## Open questions

? whether a later build or a mode that is not in this executable fetches them.
