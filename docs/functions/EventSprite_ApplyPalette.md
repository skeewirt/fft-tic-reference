# EventSprite_ApplyPalette

- **Address:** `0x1402735F0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventSprite_ApplyPalette(int slot, int side, int palette)`
- **Callers:** EventScript_Run (opcode 0x7F), SceneUnit_RequestMotion
- **Callees:** ClutBank_CopyRow, SceneObject_FindBySlot, SceneUnit_BuildPalette, SceneUnit_SetFlag12C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a unit one of the 16 palettes of the event sprite on page `side`: the body of opcode 0x7F, also called by SceneUnit_RequestMotion in one event.

## Behavior

- V: stores palette + 100 x (side + 1) in g_EventSpritePaletteBySlot[slot].
- V: copies the 16 colours of palette `palette` of the page (page +0x16E8 + 32 x palette; the code adds 0x7CE8 x side to page 0's address 0x140CE4948) into row `slot` of colour bank 3, and those of palette `palette` + 8 into row `slot` of colour bank 10, with ClutBank_CopyRow.
- V: then calls SceneUnit_BuildPalette and SceneUnit_SetFlag12C on the unit's scene object.
- V (seen live 2026-12-06, a battle): a generic Archer drawn in an event sprite frame took the event character's own colours at once; returned to its own frames, it kept those colours, and setting its g_EventSpritePaletteBySlot entry back to 0 did not restore its own (behaviour EventSpritePaletteOutlastsThePose).

## State touched

- Calls: [ClutBank_CopyRow](ClutBank_CopyRow.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [SceneUnit_BuildPalette](SceneUnit_BuildPalette.md), [SceneUnit_SetFlag12C](SceneUnit_SetFlag12C.md)

## Referenced by

- Called by: [SceneUnit_RequestMotion](SceneUnit_RequestMotion.md)
- Called by event opcodes: [0x7F](../opcodes/README.md)
- Observed behaviours: [EventSpritePaletteOutlastsThePose](../behaviors/EventSpritePaletteOutlastsThePose.md), [EventSpritesInStockScripts](../behaviors/EventSpritesInStockScripts.md)

## Notes

Read whole in IDA (2026-12-06); was sub_1402735F0. Opcode 0x7F passes its operand 3 as the side and its operand 4 as the palette.

## Open questions

? what restores a unit's own colours afterwards in the game's events (colour bank 4 row `slot` did not hold the unit's colours in the battle read).
