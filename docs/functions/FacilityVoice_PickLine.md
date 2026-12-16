# FacilityVoice_PickLine

- **Address:** `0x1401D8E90`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int FacilityVoice_PickLine(..., int key, int index)`
- **Callers:** sub_1401E30EC, sub_1401E3FF4
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_1401D8B80, sub_1401D9C20, sub_1401E8AF4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rolls a facility voice line from a FacilityVoicePattern row: each entry of the row's list has a percent chance.

## Behavior

- V: the key is the third argument, table FacilityVoicePattern (nxd 203). The row string at +8 (column path) is only tested for being non-empty here and is also passed to sub_1401D9C20.
- V: the list at +0xC (column lines; address = row + the dword at +0xC) has 16-byte entries chosen by the second argument. Entry +8 is a weight clamped to 100; a global xorshift roll of 0..99 below it succeeds and the entry's dword +4 (the cue slot in the pattern's unlines bank) is passed to sub_1401D9C20. The entries' two strings (+0 and +12) are not read.
- V (2026-12-15): sub_1401D9C20 allocates a 72-byte ffto::Game::Sound::FacilityVoice entry (vtable +16): Resource_FindOrOpen opens the row's path bank and stores the handle at +24; when the bank opens the picked entry value is stored at +40 as the cue slot; the pattern key is at +36; +32 is the lifetime 30.0 float; +56 is a 24-byte list sentinel. In the six stock banks the FacilityVoicePattern entry values equal the cue slots (1,10,20,30,40 or 1,2) and the PZD facilityvoice entries map to the same slots.
- V: the FacilityVoicePattern rows 1..6 name sound/voice/unlines/faNNN/vo_faNNN_facility.sab; entry +4 is the cue slot (fa001 1,10,20,30,40; fa002 1,20,30,40,50; fa003 1,20,30,40; fa004 1,10,20,30; fa005 1; fa006 1,2) and +8 is a percent weight clamped to 100 (fa006 cue 2 = 30). sub_1401D9C20 creates the 72-byte facility entry: bank handle +24, pattern key +36, cue +40 when the bank opens, lifetime +32 = 30.0. All 84 facilityvoice PZD lines (6 files) map 1:1 by code/take to the six banks.
- V: the cue itself is a Sound kind 2 (RandomSound) in the unlines bank; once the cue slot is chosen, the bank picks one of its weighted takes at start (behavior SoundTakeSelection), so the FacilityVoicePattern weight picks the cue and the Sequence +16 weights pick the take inside it.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Observed behaviours: [FacilityVoiceLineChance](../behaviors/FacilityVoiceLineChance.md), [SoundTakeSelection](../behaviors/SoundTakeSelection.md), [VoiceBankIndex](../behaviors/VoiceBankIndex.md)

## Notes

Name is ours. Reads FacilityVoicePattern +8 and +0xC (the row dword at +0xC is read at 0x1401D8F88).

## Open questions

None recorded.
