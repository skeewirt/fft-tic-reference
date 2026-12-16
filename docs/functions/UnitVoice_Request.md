# UnitVoice_Request

- **Address:** `0x1401D861C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void UnitVoice_Request(void *list, int unitVoiceId, int pattern, int force, int noDelay)`
- **Callers:** sub_1401585EC (UnitVoice 1 with the pattern of CharaName 1, when input action 0xB3 is pressed and no voice is pending), sub_1401D7874 (a wrapper that resolves the pattern from job and name), sub_1401F16F4 (UnitVoice 4 with the pattern of CharaName 1 when the deployment commence check passes)
- **Callees:** UnitVoiceEntry_Create, UnitVoiceEntry_Play, sub_1401E8AF4, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Asks for a unit voice line (a menu or deployment cue) of a voice pattern: rolls its chance, picks the cue and starts or queues it on the pattern's voice object.

## Behavior

- V: gives up when the pattern is 0, the VoicePattern row (table 185) is missing, or its unit_path (+0x10) is empty.
- V: UnitVoice row (table 204) of unitVoiceId: the chance is 100 when force == 1, else row +0x10, capped at 100; a roll of the game's xorshift generator (r * 100 >> 32) must be below the chance.
- V: the cue is UnitVoice +0xC; when the pattern row's byte +0x14 is non-zero and UnitVoice +0x8 is non-zero, the cue is that of the UnitVoice row named by +0x8.
- V: the delay is 0.0 when noDelay != 0, else the float at UnitVoice +0x18.
- V: looks in the list (a1 +8) for a node whose object carries the same pattern (object +24); none -> UnitVoiceEntry_Create builds one and links it; found -> UnitVoiceEntry_Play(object, cue, delay).
- V: the pattern's unit_path names a multi-cue unlines unit bank (66 banks: 48 localized character banks, 18 plain monster banks). UnitVoice rows 1..9 use cue slots 1/10/20/30/40/50/60/70/80 = unit_soft_reset; unit_chara_select; unit_job_change; unit_sortie_decision; unit_sortie_select; unit_join_member; unit_refused_member; unit_join_guest; unit_treachery_gaffgarion. Chance is 100 on every row and delays are 0 / 0.3 / 0 / 1.0 / 0 / 0.7 / 0.4 / 0.5 / 1.5 s. The 48 character banks' takes map 1:1 to the 495 PZD unitvoice lines; monster banks have no PZD text.

## State touched

- Calls: [UnitVoiceEntry_Create](UnitVoiceEntry_Create.md), [UnitVoiceEntry_Play](UnitVoiceEntry_Play.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_VoicePatternTable](../globals/g_VoicePatternTable.md), [g_UnitVoiceTable](../globals/g_UnitVoiceTable.md), [g_SoundManager](../globals/g_SoundManager.md)
- Writes: [UnitVoiceEntry](../structs/UnitVoiceEntry.md)

## Referenced by

- Called by: [UnitVoice_PlayForUnit](UnitVoice_PlayForUnit.md)
- Observed behaviours: [SoundTakeSelection](../behaviors/SoundTakeSelection.md), [VoiceBankIndex](../behaviors/VoiceBankIndex.md)

## Notes

The list is the sound manager's unit voice list (manager +1264). sub_1401E8AF4 is the game's xorshift128 generator.

## Open questions

? what the replacement cues selected by VoicePattern +0x14 sound like.
