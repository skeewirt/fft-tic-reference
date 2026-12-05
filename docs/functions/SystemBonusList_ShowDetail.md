# SystemBonusList_ShowDetail

- **Address:** `0x140195DD0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SystemBonusList_ShowDetail(void *screen, void *entry, int index)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the detail of a system bonus: title and description.

## Behavior

- V: SystemBonusItem title (+0x4) in the node at +1128, description (+0x8) in the scroll text at +824; the list entry's owned byte picks text id 3702 or 3703 and a state.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Notes

Name is ours.

## Open questions

None recorded.
