# MenuFiguresAreLitByTheirPlaceInTheList

- **Kind:** observed behaviour
- **Scope:** engine (figures of units in the menus)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [RosterCell_RefreshUnit](../functions/RosterCell_RefreshUnit.md), [CharaRender_DrawFrame](../functions/CharaRender_DrawFrame.md), [CharaRender_LutUvForQuad](../functions/CharaRender_LutUvForQuad.md), [UnitCardRecord](../structs/UnitCardRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A figure on the menus' unit list is lit by a small light sheet, by the cell of its place in the list. The sheet has 50 different places: five columns and ten rows.

## Behavior

- V: the sheet is the texture bg/textures/lut_uichara.tga, 128 x 128. Its cells lie in the lower 40 lines (88 to 127), columns 0 to 79, ten rows of cells that are all alike; everything else is black.
- V: a card asks for column place % 5 and row place / 5. A column is moved by 5, 10 or 15 for a figure that is marked by its flags.
- V: a figure that asks for no cell (-1) gets cell 2, 2: the Status page, the Job Tree, the shops.
- V: the colour drawn is 2 x picture x light, so a cell of the black part makes a black figure. The rows from 10 on lie there; the game's own party of 50 ends with row 9.

## Open questions

None recorded.
