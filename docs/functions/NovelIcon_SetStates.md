# NovelIcon_SetStates

- **Address:** `0x14017F44C`
- **Area:** [Data access](../areas/data.md)
- **Prototype:** `void NovelIcon_SetStates(void *node, unsigned pin, unsigned background)`
- **Callers:** NovelIcon_Apply
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays the pin-position state and the background state of a novel page icon node, but only when the value changed.

## Behavior

- V: when pin < 3 and changed, stops every state in the pin state name list and plays the one for the index ('PinPRight' 0, 'PinPCenter' 1, 'PinPNone' 2); for the blur child node it plays 'Blur' when pin < 2 and 'NoBlur' otherwise.
- V: when background < 2 and changed, stops the background state list and plays 'TranslucentBG' for 0 or 'OpaqueBG' for 1.

## Referenced by

- Called by: [NovelIcon_Apply](NovelIcon_Apply.md), [NovelScreen_ShowBook](NovelScreen_ShowBook.md)

## Open questions

None recorded.
