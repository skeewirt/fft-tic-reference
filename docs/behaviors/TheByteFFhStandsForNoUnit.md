# TheByteFFhStandsForNoUnit

- **Kind:** observed behaviour
- **Scope:** engine (battle unit numbers)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_TurnEngine](../functions/Battle_TurnEngine.md), [BattleAction_StartScript](../functions/BattleAction_StartScript.md), [ScreenTaskSet_Start](../functions/ScreenTaskSet_Start.md), [BattleEventCond_Eval](../functions/BattleEventCond_Eval.md), [Battle_CheckEventsForNoUnit](../functions/Battle_CheckEventsForNoUnit.md), [Ai_SurveyTargets](../functions/Ai_SurveyTargets.md), [Battle_BuildTargetList](../functions/Battle_BuildTargetList.md), [BattleVoice_IsSuppressed](../functions/BattleVoice_IsSuppressed.md), [g_BattleCheckUnit](../globals/g_BattleCheckUnit.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Where the battle code keeps or hands on the number of a unit, 0xFF usually means that there is none. With 21 records it can never be a unit's number.

## Behavior

- V: Battle_TurnEngine's searches for the unit that has the next turn start with 0xFF as the unit found and ask for it at the end (0x14030F356 and 0x14030F397, 0x14030F4F6 and 0x14030F53D).
- V: BattleAction_StartScript and ScreenTaskSet_Start leave the panel's actor or target as it is when they are given 0xFF, so the words behind them never hold it; the test for it at 0x140227F65 (UnitPanel_FillEffectLine) never comes true.
- V: g_BattleCheckUnit, a voice line's request (+0x0C, the speaker itself), the end of a target list and the AI's best target are kept the same way.
- V: not everywhere: g_BattleTurnSlot starts at -1, a turn order entry ends with 31, and the unit whose move range is built (0x14188260D) is 0x7F for none.

## Notes

See also SomeUnitNumbersShareTheirByteWithFlags.

## Open questions

None recorded.
