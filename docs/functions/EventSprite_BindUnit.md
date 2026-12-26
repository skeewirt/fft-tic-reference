# EventSprite_BindUnit

- **Address:** `0x140273468`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int EventSprite_BindUnit(int slot, int side)`
- **Callers:** sub_14023A0B4 (while g_EventSpriteBindRequest is 0 or more)
- **Callees:** SceneObject_FindBySlot, sub_1400CB5B4, VramPage_CopyRect, sub_14025FE14

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives an event sprite page to one unit: copies a strip of that unit's own sprite data into the page below the event picture and makes the unit the page's owner. Opcode 0x5C asks for it.

## Behavior

- V: returns 0 unless the owner dword of page `side` reads 254 (an event sprite is shown there).
- V: looks for the first page whose in-use word (+4) is 0 and returns 0 when there is none; that page's picture buffer (+0x18E8) is used as scratch.
- V: fills that buffer from the unit's look pool record (g_LookPool + 2 + 0x32D6 x pool, pool = byte 1 of the unit's scene object name) through sub_1400CB5B4, copies it to page `side`'s rectangle (+0xC) with VramPage_CopyRect, then copies the 64 x 32 video memory block of the unit's pool (x = 64 x (pool / 8 + 13), y = 32 x (pool % 8 + 8)) to that rectangle's x and y + 200 with sub_14025FE14.
- V: sets page `side`'s in-use word to 2, its state word to 1 and its owner to slot + 128, and returns 1.
- I: rows 200 and down are where frames 35..39 of a stock block point (format EvtchrBlock), so bound frames can show the unit's own strip.
- V (2026-12-26): the look's second palette row is found the same way as in SceneUnit_LoadExtraPage (0x14027354B): x = (look record / 8 + 13) x 64.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [VramPage_CopyRect](VramPage_CopyRect.md)

## Notes

Read in IDA (2026-12-06); was sub_140273468. No stock enhanced event script uses opcode 0x5C (560 scripts walked, 2026-12-06).

## Open questions

? what sub_1400CB5B4 converts (I: the pool's classic picture into the page's picture layout); ? which part of the unit's sheet the 64 x 32 block is.
