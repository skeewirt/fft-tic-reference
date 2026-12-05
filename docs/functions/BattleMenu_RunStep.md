# BattleMenu_RunStep

- **Address:** `0x1402381C4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleMenu_RunStep(void)`
- **Callers:** sub_140238360
- **Callees:** SceneTask_Start, SceneTask_WaitFrame, SceneTask_Terminate

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs one step of the battle menu step table: sets the current menu and starts the step's task.

## Behavior

- V: the step id comes from the scene task block; with option bits 0x18000 set it is replaced by the step's alternate id (+24).
- V: waits until the previous task and a busy test are done, then copies the step's menu id, screen code, auxiliary word and flag into the menu node and globals.
- V: step 31 first starts a fixed task; every step then starts its own task function (+16) in slot 8.
- V (2026-12-05): the 32-byte entry of tbl_BattleMenuSteps (0x140809960, 61 steps): i16 +0 -> dword_140782CCC (the current menu id); i16 +4 = the window record index in g_BattleMenuBlock (88-byte records); i16 +2 -> that record's +28 and i16 +8 -> its +32; i16 +6 -> word_140782B2C; qword +16 = the task function; i16 +24 = the alternate step taken while any of the bits 0x18000 of dword_140782A24 is set.
- V (seen live 2026-12-05, Enhanced, a random battle): a trace on its read of the table (0x1402381F9) hit 3 times on one turn of command menu use and 11 times over the Abilities list, a job command's list and the System Menu, so Enhanced runs this table.

## State touched

- Calls: [SceneTask_Start](SceneTask_Start.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [SceneTask_Terminate](SceneTask_Terminate.md)

## Referenced by

- Reads tables: [BattleMenuSteps](../tables/BattleMenuSteps.md)

## Open questions

None recorded.
