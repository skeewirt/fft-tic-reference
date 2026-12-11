# SceneUnit_DrawList

- **Address:** `0x140261B14`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 SceneUnit_DrawList(uint8_t *list, int count, int first, int16_t *origin, int unused, int16_t flags, int *scale, void *page, void *scene, void *pos, int depth, void *offset, float *shift)`
- **Callers:** SceneUnit_Draw, sub_1402664C8, sub_140266768, sub_140266910
- **Callees:** sub_140260B3C, sub_140260CF0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws the pieces of one piece list of a battle unit.

## Behavior

- V: does nothing for a unit whose byte +143 has bit 0x40.
- V: sets up the list's turn and scale (sub_140260B3C: the angle word at list +12, in 1/4096 of a turn, about the origin given) and then emits the pieces (sub_140260CF0).
- V: a unit whose body frame (+512) is 0xD2 or more is emitted twice.
- V: in sub_140260CF0 the flags' bits 2 and 4 mirror the whole unit (a piece's x or y is negated together with its size), while a piece's own flip bits only swap its picture's edges.

## State touched

- Calls: [sub_140260CF0](sub_140260CF0.md)

## Referenced by

- Called by: [SceneUnit_BuildStatusIconPieces](SceneUnit_BuildStatusIconPieces.md), [SceneUnit_Draw](SceneUnit_Draw.md), [SceneUnit_DrawExtraCopies](SceneUnit_DrawExtraCopies.md)
- Observed behaviours: [ABattleUnitDrawsFourSpriteLayersInItsOrderRow](../behaviors/ABattleUnitDrawsFourSpriteLayersInItsOrderRow.md)

## Notes

Read in IDA (2026-12-02); was sub_140261B14. A piece list: +3 count, +4 page word, +6 palette word, +8 / +10 scale (0x1000), +12 angle, pieces of 7 bytes from +14.

## Open questions

? sub_140260CF0 in full (the depth and light per piece).
