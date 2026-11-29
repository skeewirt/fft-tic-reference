# OutfitterAmountWrapsAndCaps

- **Kind:** observed behaviour
- **Scope:** Outfitter > Buy > amount window
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The amount window of an Outfitter purchase starts at 1 and steps by 1 with up / down, wrapping at both ends. The top is the smaller of 99 minus the count already held and the gil divided by the price.

## Behavior

- M: down at 1 jumped to 98 for an Oak Staff held once (price 120, 16,065 gil): 99 - 1 = 98, below 16,065 / 120.
- M: down at 1 jumped to 20 for a White Staff held 0 (price 800, 16,065 gil): floor(16,065 / 800) = 20, below 99.
- M: up at the top went back to 1; left and right changed nothing.
- M: Back on the confirm returned to the amount window with the amount kept and the gil unchanged.

## Open questions

? whether an item whose price is above the gil opens the window at all.
