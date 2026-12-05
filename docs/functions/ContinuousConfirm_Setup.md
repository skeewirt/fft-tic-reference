# ContinuousConfirm_Setup

- **Address:** `0x14014F264`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_Setup(UIAddonFFTOBattleContinuous *addon)`
- **Callers:** ContinuousConfirm_OnReady
- **Callees:** ContinuousConfirm_SetPointLabel, ContinuousConfirm_SetMarkerTexture, GUIState_AddListener

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the continuous-battle screen from the kept row entry: titles, buttons, the map timeline, the background part and the point states.

## Behavior

- V: entry +0x5C (title_text) non-zero -> that UI line to 'Text00'; +0x30 (place_name) -> 'TextPlaceTitle'; +0x34 (place_name_2) -> 'TextBattleMapTitle'.
- V: button layout: the button_texts count (entry +0x2C) == 2 -> 2 buttons, else battle_number (+0x68) == 1 -> 1, else 2; the battle buttons come from the button_texts list (state 'Battle') or text 1522 ('Commence Battle'); unless battle_number is 1 one more button, text 1523 ('Save Progress', state 'Save'), is added.
- V: addon +940 = 88 + (battle_number != 1), the dialog id of the confirm window ('ComfirmWindow'); the continuous_battle_timeline (+0x40) is played on 'MapAll'; background_part (+0x50) -> the 'ImgBG' part index (+248).
- V: then ContinuousConfirm_SetPointLabel(0) and ContinuousConfirm_SetMarkerTexture run; every continuous_battle_timelines (+0x08) point state name is kept (addon +992 onward) and registered with GUIState_AddListener; element 0 of continuous_battle_timelines_2 (+0x10) is played.

## State touched

- Calls: [ContinuousConfirm_SetPointLabel](ContinuousConfirm_SetPointLabel.md), [ContinuousConfirm_SetMarkerTexture](ContinuousConfirm_SetMarkerTexture.md), [GUIState_AddListener](GUIState_AddListener.md)

## Referenced by

- Appears in flows: [ContinuousBattleConfirmScreen](../flows/ContinuousBattleConfirmScreen.md)
- Called by: [ContinuousConfirm_OnReady](ContinuousConfirm_OnReady.md)

## Open questions

None recorded.
