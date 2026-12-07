# AOneColourRowMakesASilhouette

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [ClutBank_CopyRow](../functions/ClutBank_CopyRow.md), [SceneUnit_DrawFrame](../functions/SceneUnit_DrawFrame.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A colour row whose 15 visible colours are one colour, copied into a unit's row of colour bank 3, draws that unit as a flat silhouette in the HD drawing, whatever its sprite: the row's index layout does not matter.

## Behavior

- V (code read): SceneUnit_DrawFrame gives every piece list the unit's palette word (+22, row = the unit's scene slot); ClutBank_CopyRow(src, 3, row, 0) replaces that row's 16 words, its colour entries and the uploaded image.
- V (seen live 2026-12-06, a battle, Enhanced HD): a row of colour 0 transparent and colours 1..15 all 0x8421 (near black) copied into the rows of three generic units (two Squires and an Archer) drew all three as black shapes of their own outline; a fourth unit kept its colours; copying the saved rows back restored them.
- V (live read): the row a unit uses is its scene slot (palette word 0x78C0 + slot), not its place on screen.

## Notes

The status colours of the game (stone and the like) are other rows of the same manager; not compared.

## Open questions

None recorded.
