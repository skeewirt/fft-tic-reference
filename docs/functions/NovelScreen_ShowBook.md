# NovelScreen_ShowBook

- **Address:** `0x14017E244`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void NovelScreen_ShowBook(void *agent)`
- **Callers:** NovelScreen_OnAction (65537)
- **Callees:** GUITextNode_SetString, GUINode_FindState, GUINode_PlayState, NovelIcon_SetStates

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Prepares the page's screen for the open book: its title and the look of its title page.

## Behavior

- V: the book is reader +80. Title (nxd.Book +0x14) into the text at screen +80; the node at screen +72 plays the state named in the table 0x14070E0D8 by the book's number: Mesas_Musings, Nanais_Histories, Oeilvert, Enavia_Chronicles, Scriptures_of_Germonique. The table has five entries and the number is not checked.
- V: then NovelIcon_SetStates(screen, 2, 0).

## State touched

- Calls: [GUITextNode_SetString](GUITextNode_SetString.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [NovelIcon_SetStates](NovelIcon_SetStates.md)

## Referenced by

- Called by: [NovelScreen_OnAction](NovelScreen_OnAction.md)

## Notes

Name is ours (was sub_14017E244).

## Open questions

None recorded.
