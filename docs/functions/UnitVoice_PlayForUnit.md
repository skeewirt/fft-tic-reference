# UnitVoice_PlayForUnit

- **Address:** `0x1401D7874`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64 UnitVoice_PlayForUnit(void *soundManager, int kind, uint8_t job, uint32_t nameNumber, bool hasSaveRecord, ...)`
- **Callers:** Battle_InitScene, sub_140113F40, sub_14013F71C, sub_1401F5CEC, sub_140214610, sub_1402EEE30
- **Callees:** Unit_GetVoicePatternId, UnitVoice_Request

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays a voice line of a given kind for a unit: the voice pattern comes from the unit's job and name number, and the request goes to the unit voice player.

## Behavior

- V: asks Unit_GetVoicePatternId with the job byte, the name number and the flag argument, then calls UnitVoice_Request on the manager +1264 with the kind and the pattern it got.
- V (read in the callers' code, so these numbers are not in this function's own code): the callers pass the unit's job byte (+3) and name number (+508), with the flag set when the unit has a save record (+2 not 0xFF); Battle_InitScene uses kind 6 when a unit joins at the after-battle screen and kind 7 when it is refused; other callers use kinds 5, 8 and 9.
- V (read in Guild_ScreenAction's code): it calls this for the recruit candidate g_SelectedUnitIndex with the candidate record's job byte (+2) and name number (+0x230) and one of the kinds 2, 3 and 5 picked at random; seen live 2026-12-12: pad R3 ('Listen to Voice') on a candidate ran it with that candidate's name number.
- V: the pattern id comes from Unit_GetVoicePatternId (job voice_pattern first, else CharaName link tag 124 or VoicePatternSituation tag 247); the kind argument is a UnitVoice row key 1..9. Only UnitVoice rows 5 and 6 set the replacement field (+8 = 2), so the alternate flag makes those two lines play UnitVoice row 2's cue (10).

## State touched

- Calls: [Unit_GetVoicePatternId](Unit_GetVoicePatternId.md), [UnitVoice_Request](UnitVoice_Request.md)

## Referenced by

- Called by: [Deployment_ConfirmPlacement](Deployment_ConfirmPlacement.md), [Guild_ScreenAction](Guild_ScreenAction.md)
- Observed behaviours: [CharaNameVoices](../behaviors/CharaNameVoices.md), [NameNumberReaders](../behaviors/NameNumberReaders.md), [VoiceBankIndex](../behaviors/VoiceBankIndex.md)

## Notes

The name is ours (the database label was sub_1401D7874).

## Open questions

? what kinds 2, 3, 5, 8 and 9 stand for (the Warriors' Guild's 'Listen to Voice' picks one of 2, 3 and 5 at random).
