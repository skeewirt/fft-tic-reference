# BookShelf_ShowBook

- **Address:** `0x1401672A0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char BookShelf_ShowBook(void *screen)`
- **Callers:** BookShelf_Fill, the shelf's focus change
- **Callees:** GUITextNode_SetString, GUINode_FindState, GUINode_PlayState, GUINode_StopState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the title and the description of the book under the hand.

## Behavior

- V: nothing when the place (+1412) is the one shown last (+1416). Title = nxd.Book +0x14 into the text at +80, description = +0x18 into the one at +88; then the node at +72 plays Show, or Hide when no place has the hand.

## State touched

- Calls: [GUITextNode_SetString](GUITextNode_SetString.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_StopState](GUINode_StopState.md)

## Notes

Name is ours (was sub_1401672A0).

## Open questions

None recorded.
