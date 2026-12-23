# SystemBonus_Refresh

- **Address:** `0x1401009E8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SystemBonus_Refresh(void *state, char force)`
- **Callers:** not recorded
- **Callees:** BonusEntitlement_IsOwned, NxdTable_GetSetEntries, sub_1400FF6B8, CharaColorSkin_Resolve, SceneUnit_RunPlacement, SceneUnit_ApplyStatusVisuals

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Re-evaluates which of the ten system bonuses the player owns and applies the changes (situation flags, unit colours).

## Behavior

- V: for the ten SystemBonusItem rows by index: owned = (link table is the entitlement table, 314) and BonusEntitlement_IsOwned(314, key).
- V: when owned differs from the bonus's byte in the state (+16 + 2 x key) (or when forced / owned): updates it and walks the SystemBonusItemContents set of that key: a link to a SystemBonusSpecialItem whose own link is table 120 sets or clears a UserSituation flag (sub_1400FF6B8 on g_UserSituation with the special item's +0xC).
- V: on a removal, when that flag id is 25, 26 or 27 (the three Ramza colour sets in the stock rows), CharaColorSkin_Resolve runs; then the unit colours are re-applied for every scene object (CharShape table 174 skin, SceneUnit_RunPlacement, SceneUnit_ApplyStatusVisuals).

## State touched

- Calls: [BonusEntitlement_IsOwned](BonusEntitlement_IsOwned.md), [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [CharaColorSkin_Resolve](CharaColorSkin_Resolve.md), [SceneUnit_RunPlacement](SceneUnit_RunPlacement.md), [SceneUnit_ApplyStatusVisuals](SceneUnit_ApplyStatusVisuals.md)
- Reads: [g_SystemBonusItemTable](../globals/g_SystemBonusItemTable.md), [g_SystemBonusSpecialItemTable](../globals/g_SystemBonusSpecialItemTable.md), [g_SystemBonusItemContentsTable](../globals/g_SystemBonusItemContentsTable.md)

## Referenced by

- Called by: [sub_1402CF768](sub_1402CF768.md)
- Observed behaviours: [SystemBonusRefreshAndGrant](../behaviors/SystemBonusRefreshAndGrant.md)
- Resolves registries: [SystemBonusLinkTargets](../registries/SystemBonusLinkTargets.md)

## Notes

Link columns are read as {u16 table id, u32 key} (see the behaviour SystemBonusLinks). The cache pointers are qword_143CDA420 / 143CDA400 / 143CDA428.

## Open questions

? the caller.
