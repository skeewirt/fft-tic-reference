# SeadConfig_LoadCategoryLayers

- **Address:** `0x1404FA270`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SeadConfig_LoadCategoryLayers(SeadCategoryLayer *out, int *count)`
- **Callers:** sub_14009A178
- **Callees:** sub_14051F8C0, sub_14051FE60, nullsub_1, lambda constructor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the ctgl chunk of sead.config into 260-byte runtime category-layer records (id and name).

## Behavior

- V: gets the CategoryLayerChunk with sub_14051F8C0 and each entry with sub_14051FE60.
- V: copies the entry name (entry + u16[+2]) into runtime +4 and entry byte +1 (layer id) into runtime +0; returns the number of layers copied in *count.

## Referenced by

- Observed behaviours: [SeadConfigMixer](../behaviors/SeadConfigMixer.md)
- Reads file formats: [SeadConfigFile](../formats/SeadConfigFile.md)

## Notes

Stock layers: 0 default, 1 debug, 2 mode, 3 pause, 4 jingle. The runtime category applies layer >= 0 to slot layer+4, -2 (SDebug) to slot 0 and -3 (SUserConfig) to slot 1.

## Open questions

None recorded.
