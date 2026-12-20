# VictoryPageSpoilsPanel

- **Kind:** observed behaviour
- **Scope:** the SPOILS OF WAR panel of the victory page
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [sub_140141694](../functions/sub_140141694.md), [sub_140141F34](../functions/sub_140141F34.md), [sub_140142014](../functions/sub_140142014.md), [sub_1400EAFD0](../functions/sub_1400EAFD0.md), [sub_1402C53F0](../functions/sub_1402C53F0.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the victory page lays out and fills its spoils: a gil row and four award rows, found by name, filled by one drawer.

## Behavior

- V (layout): the panel is the component Reward (560 x 520), placed at (142, 518) in the page's root component Result. Its LayerRoot holds BonusMoney and five layers, each holding one row: Layer00 at (23, 57) with RewardContents00 (the gil figure), Layer01..Layer04 at x 539, y 57 / 112 / 167 / 222 with RewardContents01..04 (the award lines); each row sits at (60, 0) in its layer. Between the gil and the award lines (about x 200..530 of Reward) nothing is drawn.
- V (layout): a row is the component RewardContents (560 x 50): the images IconItem (6, 2), IconGil (11, 4), Icon (11, 8) and the text Text (62, 1).
- V (layout): Reward's timelines: Show (32 frames, the rows pop in by scale and opacity, staggered), Hide, Reward00..Reward04 (one per number of lines: the rows' opacity), ShowBonusMoney (the gil row pops in, rows 1..4 set transparent) and ShowWarTrophies01..04 (row N pops in). The page's Result component plays them through its own states of the same names (ShowTitle, ShowBonusMoney, ShowWarTrophies01..04, ShowMIP, Hide), each running a Reward timeline.
- V (code): sub_140141694 binds the page: Result under the widget's first component (kept at page +48), Reward under it, and the Text part of RewardContents00..04 to the page's five text slots (page + 112 + 104 x n), then the title text (TextSubTitle/Text00, slot at +632) and the Result states above.
- V (code): sub_140141F34(page, n) finds a row by name, RewardContents%02d under Reward, for any n; sub_140142014 keeps per-row data in arrays made for five rows (kinds at page + 92 + 4 n, text slots from +112), so only rows 0..4 have a slot.
- V (code): sub_140142014 shows a row by setting its byte +416 to 1 (0 for a negative kind, which hides the line), its text through the row's text slot (text 225 or 2653), the item icon on IconItem (ItemIcon_FormatSmallPath, GUIWidget_EnsureSlotGroup on the page's widget +24, UIName_Assign to the image +232, frame +248 = 0), then plays the row's state Item or Gil (state +104 = 1, GUINode_PlayState).
- V (seen live, tested): rows added to Reward/LayerRoot as copies of RewardContents01 (named RewardContents05..08) are found by sub_140141F34 and drawn with the panel; filled the drawer's way (text, IconItem, the Item or Gil state) they look like the game's rows, and their text can be changed while the page is up. A texture assigned before its group is loaded shows nothing for about a frame; loading the group first (GUIWidget_EnsureSlotGroup) avoids it.

## Notes

The added rows are not in any timeline: they appear with the panel, without the pop-in.

## Open questions

? What byte +416 of a row node does in the renderer (set by the drawer; a row left at 0 with an empty text showed nothing). ? Whether the Mask node type can clip a row's text.
