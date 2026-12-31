# UnitDismissWindow_Show

- **Address:** `0x140121144`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char UnitDismissWindow_Show(void *window, bool open, int kind, const char *name, int page)`
- **Callers:** sub_14011545C
- **Callees:** ConfirmWindow_SetDialog, ConfirmWindow_SetArgs, ConfirmWindow_ToggleGuideBar, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens or closes the window of the party screen that asks about a unit that leaves, and the one that says it has left.

## Behavior

- V: kind 0 takes the rows 1 and 55 of nxd.UIDialog, 1 the rows 2 and 56, 2 the rows 3 and 57: the question in the window at +112, the notice in the one at +552. Kind 4 opens nothing.
- V: the unit's name is the one value both texts get.
- V: the states ShowEgg / HideEgg play for kind 2, Show / Hide for the others; page 1106 plays ShowRemoved / ShowEggRemoved, the notice.
- V (seen live 2026-12-31): kind 0 is a person, kind 1 a monster.

## State touched

- Calls: [ConfirmWindow_SetDialog](ConfirmWindow_SetDialog.md), [ConfirmWindow_SetArgs](ConfirmWindow_SetArgs.md), [ConfirmWindow_ToggleGuideBar](ConfirmWindow_ToggleGuideBar.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)

## Notes

Was sub_140121144. Kind 2 is an egg by the names of its states.

## Open questions

None recorded.
