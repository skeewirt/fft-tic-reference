# BookShelf_HandleInput

- **Address:** `0x140166D44`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char BookShelf_HandleInput(void *screen, const void *input)`
- **Callers:** sub_140166B58
- **Callees:** Input_IsActionMapped, GUICore_FocusNode

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the hand along the shelf.

## Behavior

- V: action 27 (back) reports 0 to the agent. Left: bytes +13640 (pressed) and +13644 (held) of the input state, right: +13642 and +13646.
- V: screen +1408 = books shown, +1412 = the place under the hand. A fresh press past an end goes to the other end, a held one stays. The places are 160 bytes each from +608: the node to focus, the book's number at +8.

## State touched

- Calls: [GUICore_FocusNode](GUICore_FocusNode.md)

## Notes

Name is ours (was sub_140166D44).

## Open questions

None recorded.
