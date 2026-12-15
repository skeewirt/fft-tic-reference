# SeadConfig_LoadCategories

- **Address:** `0x1404F9E50`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SeadConfig_LoadCategories(SeadCategory *out, int *count)`
- **Callers:** sub_14009A178
- **Callees:** sub_14051F850, sub_14051F7F0, sub_14052D910, nullsub_1, lambda constructor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the ctgr chunk of sead.config into an array of 268-byte runtime categories with id, name, parent id and hierarchy depth.

## Behavior

- V: opens the config file through the helper at xmmword_140C14DC8, gets the CategoryChunk with sub_14051F850 and iterates the config entries with sub_14051F7F0.
- V: for each entry it copies the name (entry+16 for version < 2, otherwise entry + u16[+2]) into runtime +4, stores entry byte +1 (id) at runtime +0, and stores the parent id at runtime +260: -1 when version < 2, -i16[+4] when version 2, signed i16[+8] when version >= 3.
- V: if out is non-null it first writes the default root category from sub_14052D910(0) (id from its +192, parent from +196, name from +216, depth word +264 from its +264) and then the config categories; depth is 1 when the parent equals the root id at manager+192, else it walks the parent chain and counts hops.
- V: when out is null it only counts the categories (+1 for the default slot) and passes the count back.

## Referenced by

- Observed behaviours: [SeadConfigMixer](../behaviors/SeadConfigMixer.md)
- Reads file formats: [SeadConfigFile](../formats/SeadConfigFile.md)

## Notes

The runtime category is 268 bytes: +0 dword id, +4 char[256] name, +260 dword parent id, +264 word depth.

## Open questions

None recorded.
