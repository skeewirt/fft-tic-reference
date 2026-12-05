# ElementMaskBits

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [Element_IconPart](../functions/Element_IconPart.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The bits of an element mask and the UIElementAttribute row key Element_IconPart derives from the highest set bit.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="fire"></a>128 | `Fire` |  | V | Row key 8 (tested as the sign of the byte). |
| <a id="lightning"></a>64 | `Lightning` |  | V | Row key 7. |
| <a id="ice"></a>32 | `Ice` |  | V | Row key 6. |
| <a id="wind"></a>16 | `Wind` |  | V | Row key 5. |
| <a id="earth"></a>8 | `Earth` |  | V | Row key 4. |
| <a id="water"></a>4 | `Water` |  | V | Row key 3. |
| <a id="holy"></a>2 | `Holy` |  | V | Row key 2. |
| <a id="dark"></a>1 | `Dark` |  | V | Row key 1. |

## Behavior

- V: the result is the row's icon_part byte (+0x8).

## Open questions

None recorded.
