# CharacterSkinToPalette

- **Kind:** flow
- **Area:** [Graphics](../areas/graphics.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a character's chosen skin becomes its sprite's palette in the previews and in battle.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 list"></a>1 list | [StatusScreen_BuildSkinList](../functions/StatusScreen_BuildSkinList.md) | V | A Chara row with chara_color_skin = 1 gives a skin list from CharaColorSkin rows (1, 0..3), each gated by its user_situation. |
| <a id="2 choose"></a>2 choose | [StatusScreen_HandleInput](../functions/StatusScreen_HandleInput.md) | V | Input action 0x8A cycles the index (UI event 139); the choice is the high byte of g_SelectedCharaSkin. |
| <a id="3 preview"></a>3 preview | [PreviewUnit_BuildSpriteRecord](../functions/PreviewUnit_BuildSpriteRecord.md) | V | The selected skin becomes the palette number (sprite record +10) of the unit in the previews; PreviewUnit_BuildRecord does the same. |
| <a id="4 battle"></a>4 battle | [SceneUnit_BuildFromQueueEntry](../functions/SceneUnit_BuildFromQueueEntry.md) | V | When CharShape char_clut is not 0 it is the CharCLUT key: row (key, 0) chara_color_skin goes through CharaColorSkin_Resolve and palette n = CharCLUT row (key, n). |

## Behavior

- V: on the job tree only the first job record keeps the skin (the others get palette 0).

## Referenced by

- Observed behaviours: [CharacterSkinChoiceOnTheStatusScreen](../behaviors/CharacterSkinChoiceOnTheStatusScreen.md)

## Open questions

None recorded.
