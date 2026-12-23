# UiLayoutFile

- **Kind:** file format
- **Extension:** `.uib`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Read by:** [GUINode_LoadTree](../functions/GUINode_LoadTree.md), [GUINode_BuildFromFile](../functions/GUINode_BuildFromFile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A layout of the Enhanced interface: the components of a screen (panels, buttons, lists) and in each its tree of nodes, with place, size, look and what each kind shows. Every offset is a signed 32-bit number counted from the record that holds it.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="magic"></a>+0 | magic | `char[4]` | V | 'UIB' and a zero byte. |
| <a id="version"></a>+4 | version | `uint32` | V | 10 in the stock files. |
| <a id="contents_offset"></a>+0x2C | contents_offset | `uint32` | V | File offset of the table of contents. |
| <a id="components_offset"></a>contents +4 | components_offset | `int32` | V | The first component record, from the table of contents. |
| <a id="component_count"></a>contents +8 | component_count | `uint32` | V | Component records of 0x40 bytes each. |
| <a id="name_offset"></a>component +0 | name_offset | `int32` | V | The component's name. |
| <a id="node_table_offset"></a>component +16 | node_table_offset | `int32` | V | A table of 32-bit offsets, one a node, counted from the table. |
| <a id="node_count"></a>component +20 | node_count | `int32` | V | Nodes directly in the component. The first of a table is drawn last, over the others. |
| <a id="size"></a>component +4 | size | `int32[2]` | V | Width and height of the component. |
| <a id="properties_offset"></a>component +12 | properties_offset | `int32` | V | The component's own effects and kind (GUIComponent_LoadProps). |
| <a id="states"></a>component +24 | states | `int32[2]` | V | Offset and count of the component's states (animations), 0x60 bytes each: +0 the name, +8 what plays: 3 a timeline, +12 / +16 its tracks (32 bytes each), +28 / +32 the nodes they move; these two offsets are counted from +8. |
| <a id="tag"></a>track +8 | tag | `int32` | V | What the track changes: UIAnim_ApplyTrack lists the tags. +12 the start frame, +20 the number of the node in the state's list, +28 the offset of the value block. |
| <a id="value"></a>track value block | value | `int32[]` | V | +48 the curve to the next key. A place, a size or a scale is two words at +116 and +120 (a block of 124 bytes); a part number is one word at +84. |
| <a id="type"></a>node +0 | type | `uint32` | V | 1 layer, 2 image, 3 text, 4 nine-part frame, 5 a second text kind (I), 6 rectangle, 7 ellipse, 8 curve, 9 collision area, 10 reference to a component, 11 resource by name, 13 mask. |
| <a id="name_offset"></a>node +4 | name_offset | `int32` | V | The node's name, by which the screens' code finds it. |
| <a id="x, y"></a>node +8 | x, y | `int32[2]` | V | Place in the parent. |
| <a id="rotation"></a>node +0x10 | rotation | `float` | V | To GUINode +88. |
| <a id="scale"></a>node +0x14 | scale | `float[2]` | V | x and y scale. |
| <a id="pivot"></a>node +0x1C | pivot | `int32[2]` | V | Used when pivot_mode is 1. |
| <a id="pivot_mode"></a>node +0x24 | pivot_mode | `int32` | V | 0: the pivot is half the size; 1: as given. |
| <a id="size"></a>node +0x44 | size | `int32[2]` | V | Width and height. |
| <a id="block_offset"></a>node +0x4C | block_offset | `int32` | V | The node's data block. |
| <a id="font_set"></a>node +0x70 | font_set | `int32` | V | Text: the font set. In a reference the same place holds the offset of the component's name. |
| <a id="children"></a>node +0x90 | children | `int32[2]` | V | Layer: offset (from the node) and count of its table of nodes, offsets counted from the table. |
| <a id="colour"></a>block +8 | colour | `uint8[3]` | V | Red, green, blue; the loader sets the fourth byte to 255. |
| <a id="colour_percent"></a>block +0xC | colour_percent | `uint8[3]` | V | A percentage for each colour (100 in ordinary nodes); the loader sets the fourth byte to 100. |
| <a id="opacity"></a>block +0x10 | opacity | `float` | V | 0 to 1. |
| <a id="visible"></a>block +0x20 | visible | `uint8` | V | 0: the node is not drawn until code shows it. |
| <a id="texture_list"></a>block +0x40 (image, frame) | texture_list | `int32[2]` | V | Offset and count of the texture references; a reference (12 bytes) leads to the name of a parts file (.utexpt), and its +8 is the number of the part. An image takes the first reference alone, whatever the count says. With none the picture has no name until code gives it one. |
| <a id="fill"></a>block +0x68 (image) | fill | `int32` | V | 0 to 3; 2 repeats the picture, or cuts it off when the node is smaller, in place of stretching it; 3 repeats it with every other one mirrored. |
| <a id="texture"></a>block +0x70 (image) | texture | `int32[2]` | V | Which texture of a parts file that lists several, used only when the second word is above 0. |
| <a id="borders"></a>block +0x68 (frame) | borders | `int32[4]` | V | Left, top, right, bottom: the edges that keep their size. The fill is at +0x78. |
| <a id="corners"></a>block +0x40 (rectangle) | corners | `uint32[4]` | V | The corners' colours: top left, top right, bottom left, bottom right. |
| <a id="text_row"></a>block +0x40 (text) | text_row | `int32` | V | The row of the UI text it shows, 0 for a text that code sets; +0x44 the offset of a string of its own, +0x48 the height of the letters, +0x5C the alignment, +0x60 what happens to a text that is too wide. |

## Behavior

- V: every node has the shared part of its block (+0 to +0x3F); what follows depends on the type (GUINode_BuildFromFile lists where each value goes).
- V (tested live 2026-12-16): a node may be added at the end of a file, its table rewritten there with one entry more; the game reads it as any other.
- V: a reference finds its component by name, the first of that name in the file (GUINode_LoadTree); two references may name one component, and each gets a component of its own built from the record.

## Open questions

? the header's other fields; ? block +4, +0x14, +0x18 to +0x1C, +0x24 and +0x28 (copied to GUINode +96, +92, +112 and +148 and two flags); ? node +0x50.
