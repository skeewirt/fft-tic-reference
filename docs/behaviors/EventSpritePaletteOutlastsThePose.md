# EventSpritePaletteOutlastsThePose

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [EventSprite_ApplyPalette](../functions/EventSprite_ApplyPalette.md), [g_EventSpritePaletteBySlot](../globals/g_EventSpritePaletteBySlot.md), [ClutBank_CopyRow](../functions/ClutBank_CopyRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A palette given by opcode 0x7F replaces the unit's colour rows; it stays after the unit returns to its own frames.

## Behavior

- V (seen live 2026-12-06): after EventSprite_ApplyPalette and request 4 (its standing motion), a generic Archer stood in its own frames in the event character's colours; g_EventSpritePaletteBySlot[slot] read 200 and setting it to 0 changed nothing on screen.
- V (live read): colour bank 4 row `slot` held a grey ramp, not the Archer's colours, so it is not a copy to restore from.

## Open questions

? which call rebuilds a unit's own colour rows (a reload of the battle does).
