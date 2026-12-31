# EffectModel_Draw

- **Address:** `0x140310CE4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 EffectModel_Draw(..., unsigned __int8 modelIndex)`
- **Callers:** EffectSequence_ProjectileFlight, EffectPalette_Step, EffectSequence_ItemFlight
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one of four small models (the arrow, the stone, a dome, the throwing star), turned, scaled and placed; the fifth argument is the effect kind record's parameter word, of which only the low byte is used.

## Behavior

- V: the object is the entry of the pointer table at 0x140683078 selected by the fifth argument (the parameter is an unsigned byte, so only the low byte of the word read from the effect kind record counts).
- V: the callers EffectSequence_ProjectileFlight, EffectPalette_Step and EffectSequence_ItemFlight pass that word (the call sites 0x140313674 and 0x14031589E lie in the first two callers, not in this body) from tbl_EffectKindRecords +2.
- V: the models (tbl_EffectModels) lie in the executable, not in a data file: 0 the arrow (19 points, 13 four-cornered and 4 three-cornered faces, also the crossbow's bolt), 1 the stone (8 points, 12 triangles), 2 a dome of 24 textured triangles (19 points), 3 the throwing star (10 points, 16 triangles). 0, 1 and 3 have a colour at every corner and no texture.
- V: a model: B = its address + 12; at B six dwords: the offset of the points from B, their count, the offset and count of the normals (not used), the offset and count of the faces. A point is x, y, z and a spare, 16 bits each; y down.
- V: a face: four bytes (drawn length, length of what follows in dwords, a flag, the kind), then for kind 0x31 three colours of 4 bytes and three point numbers of 16 bits (and a spare), for 0x39 four colours and four point numbers (the corners in the order top left, top right, bottom left, bottom right), for 0x37 three texture corners (with palette and page), three colours, three point numbers.
- V: the points are turned by the first angles (the object's own spin), then by the third argument's (its heading and pitch) and scaled by the fourth (x / 4096), then moved to the place. The arrow and the bolt are drawn at 64 / 4096, the stone and the star at 192 / 4096: the arrow is 19.5 units long (its point towards -y), the stone about 8 across, the star about 19.
- V (seen live 2026-12-31): the arrow of a bow and the stone of Throw Stone.

## Referenced by

- Called by: [EffectSequence_ProjectileFlight](EffectSequence_ProjectileFlight.md)
- Observed behaviours: [ThrownAndShotThingsFly](../behaviors/ThrownAndShotThingsFly.md)

## Notes

Behavior: ThrownAndShotThingsFly.

## Open questions

? the scale of the dome in EffectPalette_Step.
