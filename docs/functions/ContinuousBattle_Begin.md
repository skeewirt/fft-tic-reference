# ContinuousBattle_Begin

- **Address:** `0x140247A4C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousBattle_Begin(unsigned int eventId)`
- **Callers:** not recorded
- **Callees:** ContinuousConfirm_Construct, ContinuousBattle_PickRow, SceneVar_Write

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the continuous-battle confirm screen for an event: reads the ContinuousSortieConfirm row, switches the battle agent to mode 9 and attaches the screen's addon.

## Behavior

- V: EventId row of the event: word +0x10 must be 289 (link type), key = dword +0x14; ContinuousSortieConfirm row (key, 0): when byte +0x68 (column battle_number) is 1, dword_142FF9F04 = 1, SceneVar_Write(39, 0, 0) and sub_1402B8690 run.
- V: then the battle agent switches to mode 9, the agent at [[qword_143CD9DA8 + 16] + 376] gets +88 = the event id, a 1040-byte UIAddonFFTOBattleContinuous (constructor ContinuousConfirm_Construct) is attached at agent +72, and ContinuousBattle_PickRow(addon, .., event id) chooses the row entry.

## State touched

- Calls: [ContinuousConfirm_Construct](ContinuousConfirm_Construct.md), [ContinuousBattle_PickRow](ContinuousBattle_PickRow.md), [SceneVar_Write](SceneVar_Write.md)
- Reads: [g_ContinuousSortieConfirmTable](../globals/g_ContinuousSortieConfirmTable.md)
- Writes: [g_ContinuousBattleFlag](../globals/g_ContinuousBattleFlag.md)

## Referenced by

- Appears in flows: [ContinuousBattleConfirmScreen](../flows/ContinuousBattleConfirmScreen.md)
- Called by: [WorldMap_TravelOrStartEvent](WorldMap_TravelOrStartEvent.md), [WorldWalk_RunTask](WorldWalk_RunTask.md)

## Open questions

? the caller; ? what sub_1402B8690 does.
