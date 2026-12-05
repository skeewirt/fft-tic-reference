# IdRemap_Lookup

- **Address:** `0x1402BA9C8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `uint32_t IdRemap_Lookup(uint32_t id)`
- **Callers:** EventChannel_StepTask, sub_140210AF0, sub_14024A6E8, sub_1402B20E4, SoundCue_Play, sub_140346648
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Remaps an id above 0xA7 through the 406-row table `g_IdRemapPairs` (7 pairs of two dwords per row, 56 bytes); returns the replacement, or the id itself when it is not in the table.

## Behavior

- V (decompile): ids <= 0xA7 are returned unchanged.
- V: otherwise walks 406 rows x 7 pairs (table 0x140718C50, end 0x14071E520); on a match with the first dword of a pair returns the second dword; if that is -1 the result is -1.
- V: no match returns the id.
- V: the search is an inner loop of 7 pairs inside an outer loop to the end address, so the rows of seven are only the loop shape: a match in any slot of any row is taken the same way and the data is one flat ordered pair list (first match wins). The block is 0x58D0 bytes = 406 x 56 = 2842 pairs.
- V: SoundCue_Play drops results above 0x2B1. Every caller passes a sound cue id: SoundCue_Play, sub_140210AF0, EventChannel_StepTask (two sites), SceneColourPair_WriteVertexColours (two sites; the sub_14024A6E8 of the header), sub_1402B20E4 and sub_140346648.
- M: stock layout: each 56-byte row holds the variants of one source group, from = (group << 16) | variant (variant 0..6 in slot order); unused slots (0, 0xFFFFFFFF) trail and never match (0 <= 0xA7). 228 rows have 2 pairs, 60 have 3, 46 have 1, 43 have 4, 16 have 5, 7 have 7, 6 have 6; 1019 real pairs, 986 distinct from ids (33 appear twice: the later copy is dead); 2 rows mix two groups; to is a sound id (0..0x2B1 playable) or -1. See struct SoundCueRemapPair.
- V: the loop stops when the row pointer reaches the address loaded at 0x1402BA9FD (the end of the table); the table start is loaded at 0x1402BA9D0 and the match path reads the pair through that same start register.
- V (live 2026-11-12): sound cues go through it from SoundCue_Play: the Potion's effect cue 0x730000 becomes 0x137 (played) and 0x730001 becomes -1 (nothing).

## State touched

- Reads: [SoundCueRemapPair](../structs/SoundCueRemapPair.md)

## Referenced by

- Called by: [SoundCue_Play](SoundCue_Play.md)
- Observed behaviours: [SoundCuesAreRemappedBeforeTheyPlay](../behaviors/SoundCuesAreRemappedBeforeTheyPlay.md)
- Reads file formats: [EffectSoundTracks](../formats/EffectSoundTracks.md)
- Reads tables: [IdRemapPairs](../tables/IdRemapPairs.md)

## Notes

The table is 406 x 56 bytes. I: the ids are sound cue ids (every caller of SoundCue_Play passes a cue); the other callers' ids are not checked here.

## Open questions

(Answered: all callers pass sound cue ids, read in the notes of round c3.)
