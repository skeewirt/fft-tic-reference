# EnhancedScreensSkipOldWindowTables

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [sub_14022AFEC](../functions/sub_14022AFEC.md), [sub_14032EDB8](../functions/sub_14032EDB8.md), [sub_14033A37C](../functions/sub_14033A37C.md), [BattleTask_Slot13Entry](../functions/BattleTask_Slot13Entry.md), [ClassicMenu_RunScreenStack](../functions/ClassicMenu_RunScreenStack.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The executable still holds the cell lists, number field records and menu nodes of the old window code (equipment, stats and battle unit panels, unit status numbers, the old menu tree). On the Enhanced screens tested (the roster, Status, equipment, Change Job, Fitting, a battle turn and the battle Status screen) the eight tables watched were not read and the five panel builders that read them never ran.

## Behavior

- V (live, 2026-11-29): hardware read watches on eight of these tables (equipment panel cells at 0x140808D10 and 0x1408F3970, battle unit panel cells at 0x1408F7460 and 0x1408F7900, the stats panel numbers at 0x140808C10, the acting unit's and the target's status numbers at 0x140808200 and 0x140808580, the old menu tree at 0x140805480) counted no read while the roster, the Status screen, the equipment panel and list, the Change Job grid and its popup, a battle turn's command menu and the battle Status screen were open. A control watch on the party save records (0x1411A7D10) counted 3,052 reads over the same screens.
- V (live, 2026-11-29): background tracepoints on the entries of sub_14022AFEC, sub_14032EDB8, sub_14033A37C, BattleTask_Slot13Entry and sub_1402CB054 counted no call through a battle turn, the battle Status screen, the roster, Status, the equipment panel and list, the Change Job grid and popup and the Outfitter's Fitting panel; the same tracepoints counted about 127,000 calls of a text drawing function (GUITextNode_Draw) as a control.
- V (code): the old screen stack still runs from the main loop (Game_MainLoop calls ClassicMenu_RunScreenStack); the Classic game itself is a separate program that App_LaunchClassic starts.
- I: the other tables of the same old window code (layout scripts, colour sets, cursor rows, the old party menu layouts) are unread for the same reason; those whose readers were not traced were not tested on their own.

## Notes

Whether the attack preview reads the target's number record was not watched with a preview open (no enemy was in reach in the test battle); the battle Status screen and the command menu were.

## Open questions

? whether any leftover screen still reached in the Enhanced game (a developer screen, the old item pages) reads them.
