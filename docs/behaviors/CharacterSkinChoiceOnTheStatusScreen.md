# CharacterSkinChoiceOnTheStatusScreen

- **Kind:** observed behaviour
- **Scope:** engine (Chara, CharaColorSkin, CharCLUT)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [StatusScreen_BuildSkinList](../functions/StatusScreen_BuildSkinList.md), [StatusScreen_HandleInput](../functions/StatusScreen_HandleInput.md), [PreviewUnit_BuildRecord](../functions/PreviewUnit_BuildRecord.md), [PreviewUnit_BuildSpriteRecord](../functions/PreviewUnit_BuildSpriteRecord.md), [SceneUnit_BuildFromQueueEntry](../functions/SceneUnit_BuildFromQueueEntry.md), [CharacterSkinToPalette](../flows/CharacterSkinToPalette.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A character whose Chara row has chara_color_skin = 1 gets a skin switch on the status screen; the chosen skin becomes the palette of the unit's sprite in previews and in battle.

## Behavior

- V: the list is the CharaColorSkin rows (1, 0..3), gated by the user situations 0 / 501 / 502 / 503; input action 0x8A cycles it (UI event 139).
- V: the selected skin (the high byte of g_SelectedCharaSkin) becomes the palette number of the unit's sprite in the previews (sprite record +10) and, in battle, SceneUnit_BuildFromQueueEntry reads CharShape dword +0xC (char_clut) as the CharCLUT key: row (key, 0) chara_color_skin goes through CharaColorSkin_Resolve and palette n = CharCLUT row (key, n).
- V: on the job tree only the first job record keeps the skin; the others get palette 0.

## Open questions

None recorded.
