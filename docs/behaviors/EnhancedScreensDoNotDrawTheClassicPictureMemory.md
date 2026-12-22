# EnhancedScreensDoNotDrawTheClassicPictureMemory

- **Kind:** observed behaviour
- **Scope:** engine (Enhanced version, every screen seen)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [g_SaveYoxPage](../globals/g_SaveYoxPage.md), [VramPage_CopyRect](../functions/VramPage_CopyRect.md), [GameData_ReadSectors](../functions/GameData_ReadSectors.md), [g_ShopModeGate](../globals/g_ShopModeGate.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The game still loads the original version's screen pictures (title, chapter cards, world map, menus) from its numbered file pack into the picture memory at g_SaveYoxPage, but the Enhanced version draws none of them: only battle effects use that memory.

## Behavior

- V: the picture memory is 1,024 x 512 words of 16 bits; VramPage_CopyRect copies a rectangle into it.
- V (seen live 2026-12-22): with every value of the whole memory inverted while the game ran, nothing changed on the title, the prologue, the battle's title card, the battlefield with its units and menus, the world map or the roster.
- V (seen live 2026-12-22): with the screen pictures of the pack replaced by inverted ones before the start, the same screens were unchanged too.
- V: g_ShopModeGate is 1 in the Enhanced version and 0 in the Classic one; the code asks it before drawing its old screens.

## Open questions

? whether a screen not visited (the Poachers' Den, the credits, the endings) draws from it.
