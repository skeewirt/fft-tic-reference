# BookShelf_AskBookmark

- **Address:** `0x140167058`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BookShelf_AskBookmark(void *screen, unsigned int book)`
- **Callers:** BookShelf_OnAction
- **Callees:** ConfirmWindow_SetDialog, ConfirmWindow_SetArgs, ConfirmWindow_ShowHide, ConfirmWindow_Layout

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Asks whether to go on from the bookmark.

## Behavior

- V: nxd.UIDialog row 151 with the book's title as its argument, in the window at +168; +1421 = 1 while it is open.

## State touched

- Calls: [ConfirmWindow_SetDialog](ConfirmWindow_SetDialog.md), [ConfirmWindow_SetArgs](ConfirmWindow_SetArgs.md), [ConfirmWindow_ShowHide](ConfirmWindow_ShowHide.md), [ConfirmWindow_Layout](ConfirmWindow_Layout.md)

## Referenced by

- Called by: [BookShelf_OnAction](BookShelf_OnAction.md)

## Notes

Name is ours (was sub_140167058).

## Open questions

None recorded.
