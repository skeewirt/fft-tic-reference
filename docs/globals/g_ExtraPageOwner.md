# g_ExtraPageOwner

- **Kind:** global
- **Address:** `0x140CE3260`
- **Type:** `int32[2] (stride 0x7CE8)`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Owner of each of the two extra sprite pages: the drawing slot (scene unit byte +8) | 0x80 (SceneUnit_LoadExtraPage, EventSprite_BindUnit) or | 0x40 (sub_140210AF0), read back with & 0x1F, so a drawing slot above 31 cannot be stored; 254 = an event picture, 255 = free.

## Referenced by

- Observed behaviours: [SomeUnitNumbersShareTheirByteWithFlags](../behaviors/SomeUnitNumbersShareTheirByteWithFlags.md)

## Open questions

None recorded.
