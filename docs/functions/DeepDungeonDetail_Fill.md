# DeepDungeonDetail_Fill

- **Address:** `0x140161C70`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char *DeepDungeonDetail_Fill(void *screen, unsigned key)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the deep-dungeon detail panel: name and description.

## Behavior

- V: the name (+0x4) goes to the text block at +408 (arguments at +472), the description (+0x8) to the block at +512 (arguments at +576).

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Notes

Name is ours.

## Open questions

None recorded.
