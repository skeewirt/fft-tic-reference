# FixedString64_Assign

- **Address:** `0x1400FBB40`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *FixedString64_Assign(void *dst, const char *src)`
- **Callers:** EquipNotice_FillRemovedRow, RosterCell_RefreshUnit (and many others)
- **Callees:** sub_14002620C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies a C string of at most 64 characters into a 64-byte fixed string.

## Behavior

- V: strnlen(src, 64), then sub_14002620C(dst, 64, src, length).

## State touched

- Calls: [sub_14002620C](sub_14002620C.md)

## Referenced by

- Called by: [EquipNotice_FillRemovedRow](EquipNotice_FillRemovedRow.md), [RosterCell_RefreshUnit](RosterCell_RefreshUnit.md), [UnitInfo_FillFromBattleUnit](UnitInfo_FillFromBattleUnit.md), [sub_1402C1310](sub_1402C1310.md)

## Notes

Was sub_1400FBB40. Read in IDA (2026-12-12).

## Open questions

None recorded.
