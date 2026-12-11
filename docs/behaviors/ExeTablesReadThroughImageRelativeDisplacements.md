# ExeTablesReadThroughImageRelativeDisplacements

- **Kind:** observed behaviour
- **Scope:** engine (executable tables)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [SpriteEffectKindFlags](../tables/SpriteEffectKindFlags.md), [SpriteLayerByteRows](../tables/SpriteLayerByteRows.md), [EventPoseCodeFlags](../tables/EventPoseCodeFlags.md), [SettlementEventPicks](../tables/SettlementEventPicks.md), [EffectKindRecords](../tables/EffectKindRecords.md), [SpriteMotionByKind](../tables/SpriteMotionByKind.md), [sub_140260CF0](../functions/sub_140260CF0.md), [SceneUnit_BuildStatusIconPieces](../functions/SceneUnit_BuildStatusIconPieces.md), [sub_140300D74](../functions/sub_140300D74.md), [sub_1403456D4](../functions/sub_1403456D4.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Four executable tables have a live reader but no cross-reference in the database, because the reader adds the table's offset from the image base as a constant to a register that holds the image base, instead of using the table's address; a search for references to the table's bytes finds nothing.

## Behavior

- V: the compiler loads the image base into a register once and then reads [index + base register + displacement], where the displacement is the table's offset from the image base; the database makes no data reference of that form.
- V: SpriteEffectKindFlags (0x140702BE8): one reader, in sub_140260CF0 (the compare at 0x1402614E8), after the image base is loaded at 0x1402614CE.
- V: SpriteLayerByteRows (0x1406738F0): one reader, SceneUnit_BuildStatusIconPieces (image base loaded at 0x14026654A; row 0 read at 0x140266568, row 1 at 0x140266572 and 0x1402665A7, row 2 at 0x14026657D and 0x1402665B2).
- V: EventPoseCodeFlags (0x140682991): one reader, in sub_140300D74 at 0x140301051.
- V: SettlementEventPicks (0x1407BE5B0): one reader, in sub_1403456D4 (image base loaded at 0x140345710; row byte +0 read at 0x140345A05, +1 at 0x140345A7A, the candidate byte at 0x140345A5F).
- V: the readers of EffectKindRecords (0x140682FF0; byte +0 at 0x1401FAD2A, 0x140310B9D and 0x140310C5A, the word at +2 at 0x140313656, 0x140314809, 0x140315860, 0x140315C71 and 0x140315F13) and the second reader of SpriteMotionByKind (0x14026CDF6, 0x14026CDFF) use the same form; the database does show references for the first of those and for the other reader of the motion table.
- I: a table that shows no reference is therefore not proof that nothing reads it; the check that finds these readers decodes every instruction of the code segment and keeps each operand whose displacement, taken as an address or as an offset from the image base, falls inside the table.

## Open questions

None recorded.
