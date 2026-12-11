# SubtitlesComponents_Init

- **Address:** `0x140181980`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SubtitlesComponents_Init(void *ui)`
- **Callers:** not recorded
- **Callees:** GUINode_FindDescendant, GUINode_FindPartByName

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the subtitle text components and their text parts from the UISubtitlesComponent rows and clears the four text nodes.

## Behavior

- V: loops keys 0..0x4F of table 162 (cached in qword_143CDA528): component = GUINode_FindDescendant(widget, row +8 string) (0x140181A2F..0x140181A49); part = GUINode_FindPartByName(component + 272, row +0xC string) (0x140181A8A..0x140181AA4), kept only when its kind (+52) is 3.
- V: stores the components at ui +6+i (qword indexes) and the parts at +86+i; sets component +416 = 0; at the end shows the widget and clears the text nodes at qword indexes 86..89 (offsets 688..712) with the empty string.
- V: so +8 is the component (descendant) name and +0xC the text part name.

## State touched

- Calls: [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md)

## Open questions

None recorded.
