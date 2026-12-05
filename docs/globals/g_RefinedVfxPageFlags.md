# g_RefinedVfxPageFlags

- **Kind:** global
- **Address:** `0x140C6ADA0`
- **Type:** `graphics`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

three dwords (+0, +4, +8): the RefinedVFXTexture own_texture_wide flag of the effect on refined texture page 6 / 7 / 8; read by HdLayer_BuildTextures (0x1404167D8, through an address IDA shows as an offset of dwThreadAffinityMask) as the row pitch of sheet groups 15 / 16 / 17: 512 when set, 256 when clear

## Open questions

None recorded.
