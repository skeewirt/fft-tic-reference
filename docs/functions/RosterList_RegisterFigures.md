# RosterList_RegisterFigures

- **Address:** `0x140119108`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void RosterList_RegisterFigures(uint8_t *list)`
- **Callers:** not recorded
- **Callees:** sub_140297D6C, GUINode_FindPartByName, CharaRender_RegisterSlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives every cell of the roster list its figure again: each record's figure slot is registered with the cell's picture.

## Behavior

- V: walks a page's records (328 bytes each) and calls CharaRender_RegisterSlot with the sprite record at +188 and the cell's picture. The slot is the unit's place in the menus' list.
- V: CharaRender_RegisterSlot takes slots 0 to 255.

## State touched

- Calls: [GUINode_FindPartByName](GUINode_FindPartByName.md), [CharaRender_RegisterSlot](CharaRender_RegisterSlot.md)

## Notes

Was sub_140119108. Read in the disassembly (2027-01-01).

## Open questions

? who calls it (no direct call names it).
