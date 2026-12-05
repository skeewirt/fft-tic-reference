# PoachersDenNewFlags

- **Kind:** observed behaviour
- **Scope:** engine (Poachers' Den, the per-poach new flags)
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [PoachList_Build](../functions/PoachList_Build.md), [sub_1401AEEF0](../functions/sub_1401AEEF0.md), [sub_140346524](../functions/sub_140346524.md), [Tavern_HasNewEntries](../functions/Tavern_HasNewEntries.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Each poach id has a pair of flags {new, new arrival} (g_PoachNewFlags, 2 bytes per id): the first shows the blue 'new' dot on the Den's rows until the row is highlighted, the second feeds the town's 'new' notice.

## Behavior

- V: PoachList_Build copies byte 0 of the pair into the row's +40 (PoachListEntry.new_flag).
- V: sub_1401AEEF0 (the Den list screens' input), on a row highlight: for an id up to 96 whose byte 0 is set it clears byte 0 and the row's +40 and turns off the row's 'New' node (sub_1402A4804(_, row component, 0)); the test is in two copies (0x1401AEFE3, 0x1401AF313).
- V: sub_140346524 (run from WorldMap_RunSettlementActions) clears byte 1 of every held id and sets the settlement's 'has new' byte when byte 0 is still set; Tavern_HasNewEntries reads held ids with byte 0 set.
- V (seen 2026-12-04): a freshly listed carcass shows the dot; highlighting the row removes it.

## Open questions

? where the pair is set back to new (GameState_ResetParty's reset, or a first poach).
