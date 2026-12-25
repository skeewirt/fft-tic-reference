# MouseHitTestHasRoomForSeventeenDrawnUnits

- **Kind:** observed behaviour
- **Scope:** engine (battle cursor, mouse)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_MouseHitTest](../functions/Unit_MouseHitTest.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The mouse hit test gathers the drawn units in a list of 17 places with no bound; its table of click boxes per tile starts right after the list.

## Behavior

- V: every scene object whose unit record has a slot byte other than 0xFF is appended (0x1401F77DC), with no test of the count.
- V: the 17 places end where the click box table (16 bytes per tile) begins, so an 18th drawn unit writes into the boxes of the first map tiles.
- I: the effect is a wrong click box on those tiles and no crash. The stock game draws at most 16 units.

## Open questions

None recorded.
