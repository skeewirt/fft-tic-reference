# WorldCheckpoint_Take

- **Address:** `0x1402B8690`
- **Area:** [Save data](../areas/save-data.md)
- **Prototype:** `int64_t WorldCheckpoint_Take(void)`
- **Callers:** ClassicMenu_RunScreenStack, ContinuousBattle_Begin, LegacyWorldMenu_StepRosterRequest, MenuCtl_Entry28, Tavern_Leave, WorldEncounter_StartBattle, WorldEvent_StartFromResult, WorldMap_StartEventHere, WorldWalk_RunTask and three more
- **Callees:** EventVar_Read, sub_1402CEEE8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes the world checkpoint that Return to World Map goes back to.

## Behavior

- V: outside a replay (event variable 508 = 0), and while byte +100 of the global work record is 0, copies the live state into the checkpoint (sub_1402CEEE8) and sets the low dword of xmmword_142FF9E38 to 3.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [sub_1402CEEE8](sub_1402CEEE8.md)

## Open questions

None recorded.
