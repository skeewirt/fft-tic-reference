# PendingMovie_Select

- **Address:** `0x140257384`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void PendingMovie_Select(int movieKey)`
- **Callers:** BattleEventCond_Eval, OpeningMenu_Task, OpeningScene_Start, OpeningTask_4, OpeningTask_9, ScenarioSetup_ApplyRecord, SceneLoop_RunAlt, TitleScene_Task, sub_1402F0084
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Looks up a movie key in the PSPMovieFile table and remembers the movie that goes with the current shop-mode gate as the movie to play next.

## Behavior

- V: fetches the PSPMovieFile row of the key (nxd 66). With g_ShopModeGate = 0 it reads the row dword +4 (column movie, 0x140257402); otherwise the dword +8 (column movie_shop, 0x14025741D).
- V: a value of 0 or -1 does nothing; any other value has its low byte stored in the pending-movie byte (0x1407DC4A9; PendingMovie_Commit treats 0xFF as none) and dword_140808B28 is saved with it.
- I: the two columns hold the movie for the two values of the gate; the names follow the gate global's label, a shop context is not proven.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Observed behaviours: [MovieSoundBanks](../behaviors/MovieSoundBanks.md), [PendingMovieHandoff](../behaviors/PendingMovieHandoff.md)

## Notes

Reads PSPMovieFile +4 and +8 (nxd 66), g_ShopModeGate; writes the pending-movie byte and dword_140808B28. Name is ours.

## Open questions

? what dword_140808B28 holds (it is carried to dword_142E7FB08 by PendingMovie_Commit); the consumer of dword_142E7FB00.
