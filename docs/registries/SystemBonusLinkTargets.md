# SystemBonusLinkTargets

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [SystemBonus_Refresh](../functions/SystemBonus_Refresh.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The table ids a system-bonus link column can name. A link is read as {u16 table id, u32 key}: SystemBonusItem link (+0xC, key +0x10), SystemBonusItemContents link (+0x4, key +0x8) and SystemBonusSpecialItem link (+0x8, key +0xC).

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="item"></a>81 | `Item` |  | V | Contents and special-item links: an item (quantity 1 for a contents link, the special item's quantity for a special item). |
| <a id="situationflag"></a>120 | `SituationFlag` |  | V | A special-item link: a UserSituation flag set on grant, cleared on removal. |
| <a id="entitlement"></a>314 | `Entitlement` |  | V | A SystemBonusItem link: the bonus is owned when BonusEntitlement_IsOwned is true for the key. |
| <a id="systembonusspecialitem"></a>326 | `SystemBonusSpecialItem` |  | V | A contents link to a special item. |

## Referenced by

- Observed behaviours: [SystemBonusRefreshAndGrant](../behaviors/SystemBonusRefreshAndGrant.md)

## Notes

Table 295 is SystemBonusSpecialItem, 296 SystemBonusItemContents, 297 SystemBonusItem.

## Open questions

None recorded.
