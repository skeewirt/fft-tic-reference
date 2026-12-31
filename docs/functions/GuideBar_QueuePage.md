# GuideBar_QueuePage

- **Address:** `0x14013D6AC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GuideBar_QueuePage(void *bar, int page, int entries)`
- **Callers:** UIGuide_SetRow
- **Callees:** sub_1401CC2D8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the button bar at the bottom of the screen another page of nxd.UIButtonGuide, to be laid out with the bar's next frame.

## Behavior

- V: does nothing when the bar has this page (+2224) and these entries (+2228, a bit an entry) already: a screen may ask every frame.
- V: another page first empties the bar's tree of words that a screen has set for single entries (+2280); the same page with other entries keeps them.
- V: stores both and sets byte +2268, which has the bar laid out again (GuideBar_Layout).

## Referenced by

- Called by: [UIGuide_SetRow](UIGuide_SetRow.md)

## Notes

Was sub_14013D6AC. The deployment screen changes its buttons this way.

## Open questions

None recorded.
