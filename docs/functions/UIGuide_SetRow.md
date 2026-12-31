# UIGuide_SetRow

- **Address:** `0x1400EB6B4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIGuide_SetRow(void *context, int row, int mask)`
- **Callers:** Deployment_ShowGuide
- **Callees:** GuideBar_QueuePage

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the footer guide's row and entry mask, to be laid out later.

## Behavior

- V: uses the guide agent (+112 of *(qword_143CD9DA8 + 16)) when it is active (vtable +16) and its add-on (+64), as UIGuide_Set does; calls GuideBar_QueuePage(add-on, row, mask).
- V: GuideBar_QueuePage does nothing when row and mask are the ones shown; else it stores them at +2224 and +2228, clears the text overrides when the row changes and sets byte +2268. Unlike GuideBar_SetPage it does not lay the bar out itself.

## State touched

- Calls: [GuideBar_QueuePage](GuideBar_QueuePage.md)

## Notes

Was sub_1400EB6B4.

## Open questions

None recorded.
