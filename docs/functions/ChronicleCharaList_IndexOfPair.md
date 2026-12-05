# ChronicleCharaList_IndexOfPair

- **Address:** `0x14017A2E4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int ChronicleCharaList_IndexOfPair(void *list, void *pair)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the index in the current list of the pair whose LoreDictionary key equals the given pair's.

## Behavior

- V: compares the +0x8 (LoreDictionary key) of the given pair with each pair of the current list.

## Open questions

None recorded.
