# HowTheGamePicksTheBestGear

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [sub_1402875A4](../functions/sub_1402875A4.md), [sub_140287D9C](../functions/sub_140287D9C.md), [sub_14028B180](../functions/sub_14028B180.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A job change, Optimize and the Outfitter's Optimal Fitting sort the items a unit may equip with one comparator and take the first for each slot.

## Behavior

- V (code read): sub_1402875A4(party index, out) picks from the inventory (a job change, Optimize), sub_140287D9C from the shop's stock for the unit the screen shows (word 0x141811428).
- V (code read): sub_14028B180(a, b, key, order) compares two items by the key it is given; a negative answer puts a first.
- V (code read): sub_1402888E8 writes the new job into the party record (+36) before the gear is picked, so the pick is for the new job.

## Open questions

None recorded.
