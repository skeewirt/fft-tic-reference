# AppEntitlementListEntry

- **Kind:** structure
- **Area:** [Application and startup](../areas/app-startup.md)
- **Size:** 40 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One 40-byte node of the application's entitlement list (g_Application + 1488), built by BonusEntitlements_Setup from the SystemBonusEntitlement rows.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="entitlement"></a>`0x10` | entitlement | `char[17]` | V | The entitlement name (row +8), bounded copy. |
| <a id="owned"></a>`0x21` | owned | `uint8` | V | Set by the platform ownership check; BonusEntitlement_IsOwned returns it. |
| <a id="row_byte_16"></a>`0x22` | row_byte_16 | `uint8` | V | Copy of SystemBonusEntitlement byte +16; no reader of this node byte was found (scan of the 99 functions referencing g_Application). |

## Notes

Only the members above were read; the first 16 bytes and the tail are list links and padding (not read here). Detail: the sheets BonusEntitlements_Setup and BonusEntitlement_IsOwned.

## Open questions

? the reader of node byte +34.
