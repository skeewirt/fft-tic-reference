# SeadCategory_LoadOne

- **Address:** `0x14052C570`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SeadCategory_LoadOne(SeadCategory *cat, ConfigCategoryWrapper *entry, int default_depth)`
- **Callers:** sub_14052D960
- **Callees:** sub_1404FCCA0, sub_14052C300, sub_14052D910, sub_14052C440

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Initialises one runtime category from a config ctgr record: id, parent, voice limit, name, and allocates its per-layer state stacks.

## Behavior

- V: entry byte +1 (id) -> runtime +192; config signed i16 +8 (parent; -i16[+4] for version 2, -1 for version < 2) -> runtime +196; non-negative i16 +4 -> runtime +200 else 0; config name -> runtime +216.
- V: runtime +224 = default_depth + 4 and allocates 48-byte DynamicValue entries for the layer array at +56; +228 = 2 and another two 48-byte entries at +64.
- V: walks the parent chain when the parent id is positive: if no ancestor with a positive limit is found and the category is not the root (id != 0) with no parent data, sets the limit +200 to 4. Stores the inherited/nearest limiting ancestor at +184 and the root of the chain at +240.

## Referenced by

- Observed behaviours: [SeadConfigMixer](../behaviors/SeadConfigMixer.md)
- Reads file formats: [SeadConfigFile](../formats/SeadConfigFile.md)

## Notes

The runtime category exposes layer slots through SeadCategory_ApplyVolume.

## Open questions

None recorded.
