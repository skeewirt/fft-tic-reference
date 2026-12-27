# LookQueue_AddFreeSprite

- **Address:** `0x1402730C4`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int LookQueue_AddFreeSprite(char a, char b, char c, int16_t d, int16_t sprite, int unused, int16_t slot, int flag)`
- **Callers:** EventScript_Run
- **Callees:** SceneObject_FindBySlot, LookQueue_Add

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Queues the look of a sprite that belongs to no unit, for a scene slot that is free.

## Behavior

- V: returns 0 and does nothing when the slot has a scene object (SceneObject_FindBySlot).
- V: else it empties the look load queue and its loader state, calls LookQueue_Add with the arguments and no unit record, and returns 1.
- V: EventScript_Run calls it at 0x14023C94A, for event instruction 0x47: a sprite set stood on a tile.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [LookQueue_Add](LookQueue_Add.md)

## Notes

Was sub_1402730C4.

## Open questions

None recorded.
