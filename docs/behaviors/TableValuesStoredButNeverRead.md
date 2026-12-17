# TableValuesStoredButNeverRead

- **Kind:** observed behaviour
- **Scope:** engine (stored values with no reader)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [MapBlock_ApplyLayerCommand](../functions/MapBlock_ApplyLayerCommand.md), [MapRenderer_ApplyMapRow](../functions/MapRenderer_ApplyMapRow.md), [BonusEntitlements_Setup](../functions/BonusEntitlements_Setup.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Several table columns are read and copied by the game into fields that nothing ever reads: changing them has no visible effect.

## Behavior

- V: Map variation +0x30 and +0x34 are stored as floats at g_BattleControl + 689068 / + 689072 and, as (value x 12 - 36) x 4096, at +689084 / +689088. A scan of every function finds no reader of those four fields.
- V: Map variation +0x47 is stored as (value == 0) at g_CharaRenderer + 147905, the depth_write byte of draw layer 7, which DrawList_Submit reads every frame (no_depth_write). Map variation +0x44 is read by no code. (+0x45 is read: use_scene_light_color, DrawList_Submit.)
- V: SystemBonusEntitlement +0x10 is copied to the entitlement list node byte +34; no reader was found.
- V: the CharShape byte +0x2E is stored at scene unit +966; no reader.
- V: CharaPartsDrawParam +4, CharacterSortInfo +4 and +7, and the unknown04 strings of most tables are never read.

## Open questions

? whether these values are consumed in a way a static scan misses.
