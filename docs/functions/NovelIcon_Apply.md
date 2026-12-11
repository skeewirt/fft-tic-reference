# NovelIcon_Apply

- **Address:** `0x14017E000`
- **Area:** [Data access](../areas/data.md)
- **Prototype:** `void NovelIcon_Apply(void *page, int rowKey)`
- **Callers:** not recorded
- **Callees:** GuiImage_SetIconById, NovelIcon_SetStates

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies a NovelIcon row to a novel page: icon image, the pin position state and the opaque or translucent background state.

## Behavior

- V: reads the row dword +0xC (the pin_position column, 0x14017E0A6): 0 selects state index 2, 1 selects 0, 2 selects 1, any other value selects 2; the dword +0x10 (opaque_background, 0x14017E0D7) is compared with 1 for the second flag.
- V: the dword +8 (the icon column, 0x14017E102) is the icon id passed to both GuiImage_SetIconById calls (page nodes +272 and +416).
- V: the two indexes go to NovelIcon_SetStates, which plays the pin-position state ('PinPRight', 'PinPCenter' or 'PinPNone' for index 0, 1, 2) and the background state ('TranslucentBG' for 0, 'OpaqueBG' for 1).
- V: so +0xC = 0 or any unlisted value means no pin, 1 = pin right, 2 = pin centre.

## State touched

- Calls: [GuiImage_SetIconById](GuiImage_SetIconById.md), [NovelIcon_SetStates](NovelIcon_SetStates.md)

## Open questions

None recorded.
