# PoachStock_Add

- **Address:** `0x1400D6FB0`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachStock_Add(void *msg, unsigned int poach_id, int count)`
- **Callers:** Poach_GiveResult, sub_1401AEEF0, sub_1401AFC20, sub_1401AFDE4
- **Callees:** sub_1400D710C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds count to the Poachers' Den stock of one poach id (at most 99) and keeps the Den's order and sort lists in step.

## Behavior

- V: for a poach id above 96 (0x60) it does nothing: both branches test id <= 0x60.
- V: new count = the id's count (g_PoachCount, a byte per id) + count, clamped to 0..99, written back.
- V: the arrays are reached from the base of the item new flags (0x1411A7810): count at +522 (= g_PoachCount 0x1411A7A1A), order list at +619, sort list at +716, 97 bytes each, indexed by poach id (index 0 unused); it never reads an item flag.
- V: the clamped value is written back whether or not it changed; the lists are touched only when the id goes from empty to held or back.
- V: when the count goes from 0 to non-zero it inserts the id into g_PoachOrder and g_PoachSort (sub_1400D710C); when it goes to 0 it removes the id from both lists (97 entries each), moving the later entries up.

## State touched

- Reads: [g_PoachCount](../globals/g_PoachCount.md), [g_PoachOrder](../globals/g_PoachOrder.md), [g_PoachSort](../globals/g_PoachSort.md)
- Writes: [g_PoachCount](../globals/g_PoachCount.md), [g_PoachOrder](../globals/g_PoachOrder.md), [g_PoachSort](../globals/g_PoachSort.md)

## Referenced by

- Called by: [PoachersDen_AfterProcess](PoachersDen_AfterProcess.md), [PoachersDen_AfterSale](PoachersDen_AfterSale.md)
- Observed behaviours: [PoachersDenFirstVisit](../behaviors/PoachersDenFirstVisit.md)

## Notes

Name is ours. Behaviour: PoachIdsPastNinetySixAreDropped.

## Open questions

? the first argument: the function never reads it (Poach_GiveResult passes the battle message object).
