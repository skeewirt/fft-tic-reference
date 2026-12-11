# SceneUnit_CycleStatusIcon

- **Address:** `0x140266288`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char SceneUnit_CycleStatusIcon(void *unit)`
- **Callers:** SceneObjects_StepStates
- **Callees:** BattleMap_GetTileRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Steps a battle unit's overhead status icon: every 16 frames it moves to the next icon index (0..21) that the unit's scene flags call for, and sets the icon's height offset from the unit's look.

## Behavior

- V: the frame counter is +884 (counted up by 1 per call); +886 = bit 4 of it (bit 3 for icon 9), a blink phase; on every 16th frame it picks the next icon.
- V: when the scene flags +348 have any of the bits 0x1FFFC2C4, or the unit's slot +8 equals dword_140CF873C, it walks the indexes from the current one (+881) round to 21: index 0 needs flag bit 4, index 20 flag bit 0x4000000, index 21 the slot match, the others a bit of tbl overhead icon masks (exe.battle.overhead_icon_flag_masks); the first match is stored in +881.
- V: the icon offset word +882 comes from the look's attribute byte (tbl_SpriteLookAttributes, 4 bytes per look +10): kinds 4, 6 and 7 fixed values; otherwise by the motion word +508 >> 1 (26 and 52, 36 or other) and whether the unit stands on a tile whose byte 3 is 32 or more (BattleMap_GetTileRecord).
- V: the icon index kept at +881 is the column that SceneUnit_BuildStatusIconPieces uses in SpriteLayerByteRows (clamped here to 0..0x15; indexes 20 and 21 are split off before the table is read).

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Referenced by

- Observed behaviours: [StatusPropertyRecordHasNoIconField](../behaviors/StatusPropertyRecordHasNoIconField.md)

## Notes

Name is ours (was sub_140266288).

## Open questions

? which status each icon index draws; ? what dword_140CF873C holds.
