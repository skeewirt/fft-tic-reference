# PendingMovie_Commit

- **Address:** `0x140257440`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void PendingMovie_Commit(void)`
- **Callers:** EventScript_Run, OpeningMenu_Task, OpeningScene_Start, OpeningTask_4, OpeningTask_9, SceneLoop_RunAlt, Scene_StartMusic, TitleScene_Task, sub_1402F0084
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Hands the pending movie chosen by PendingMovie_Select to the movie-start state and clears the pending slot.

## Behavior

- V: when the pending-movie byte is not 0xFF it is moved into the high dword of dword_142E7FB00, dword_140808B28 is copied into dword_142E7FB08, then dword_140808B28 is reset to -1.0 and the byte to 0xFF.
- V: with no pending movie it does nothing.

## Referenced by

- Observed behaviours: [PendingMovieHandoff](../behaviors/PendingMovieHandoff.md)

## Notes

Name is ours. The consumer of dword_142E7FB00 was not followed.

## Open questions

? the consumer of dword_142E7FB00 / dword_142E7FB08.
