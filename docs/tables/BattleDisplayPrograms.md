# BattleDisplayPrograms

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable (initialised data)
- **Address:** `0x140672210`
- **Rows:** 7 rows of 64 bytes
- **Keyed by:** program id (0 empty)
- **Read by:** [BattleAction_RunScript](../functions/BattleAction_RunScript.md)
- **Row layout:** [BattleDisplayProgramRow](../structs/BattleDisplayProgramRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle display programs: up to four presentation tasks that run together for one action step, each with its scene task slot and tag. Verdict: code-table with data fields.

## Behavior

- V: BattleAction_RunScript starts task k with SceneTask_Start(slot k, task k) unless it is -1, writes tag k into the task block (+0x98), and waits until a started task's tag changes or it ends
- V: program 3 is started for every action command, 2 for Wait (I), 5 runs the forecast panels, 6 the stats panel
- V: the rows are the in-place table exe.battle.display_programs (task fields are pointer fields; -1 = none)

## Notes

Our names. Tags: V.

## Open questions

? what the first tasks sub_140227558 and sub_14022A19C draw.
