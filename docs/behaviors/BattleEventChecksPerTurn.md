# BattleEventChecksPerTurn

- **Kind:** observed behaviour
- **Scope:** engine (battle turns)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [BattleMsg_Dispatch](../functions/BattleMsg_Dispatch.md), [BattleTurn_EventCheck](../functions/BattleTurn_EventCheck.md), [BattleTurn_EndEventCheck](../functions/BattleTurn_EndEventCheck.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

When the battle checks for events (the end check, BattleMsg_Dispatch kind 8, which runs the trigger rows): twice at each unit's turn start and once after each move or action in mode 0 (BattleTurn_EventCheck), and once at each turn's end as a probe (BattleTurn_EndEventCheck); a probe whose caller does not start the event is followed by a mode-1 call, which runs nothing.

## Behavior

- V (seen live 2026-12-08, a random battle at the Siedge Weald: a trace of every kind-8 call with its mode, unit and return address over five turns): a move then Wait made one mode-0 check and the end probe; an enemy's move and attack made four mode-0 checks then the probe; the next unit's turn start made two mode-0 checks before any input.
- V (same run): g_BattleTurnResult was 256 at the turn's start and still 256 at the check after a move, so it does not tell a turn's start from a later check; the unit's moved / acted bits (+0x1B9 bits 0 and 1) do.
- V (seen live 2026-12-08): an event started at the mode-0 check of a unit's turn start (scene variable 39, BattleAction_StartScript(0, 255, 255), word_140D4080C = 1, BattleEvent_StartFromVar39, the call answering 2) played, and the unit's command menu came after it.

## Open questions

None recorded.
