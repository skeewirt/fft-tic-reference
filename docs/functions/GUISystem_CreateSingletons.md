# GUISystem_CreateSingletons

- **Address:** `0x1403D4F28`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool GUISystem_CreateSingletons(void)`
- **Callers:** sub_1400E1D30
- **Callees:** sub_1403D7F8C, sub_1403D9A54, sub_1403D7DB0, sub_1403FDE38, GUICore_Ctor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Creates, once, the GUI system's allocator and singletons: the font slots, the UI name table, the font table, the actor table, one more manager and the GUI core.

## Behavior

- V: does nothing when the GUI allocator (qword_143CDAA80) exists; otherwise allocates it (40 bytes, vtable GUIAllocator) through the allocator at +344 of the object at qword_140C696D0 +16 and initialises it (sub_1403D7F8C).
- V: then, each only when not yet set: g_GUIFontSlots (448 bytes, sub_1403D9A54); g_UINameTable (5272 bytes, vtable GUIStringTable: 127 buckets of 32 bytes, 43 name slots of 16 bytes from +4584 set to the empty string, 508 bytes from +4072 cleared; then sub_1403D7DB0); g_GUIFontTable (48 bytes, vtable GUIFontTable, byte +40 = 0); g_GUIActorTable (40 bytes, vtable GUIActorTable, a 48-byte list head pointing at itself); qword_143CDA280 (1328 bytes, sub_1403FDE38); g_GUICore (4840 bytes, GUICore_Ctor).
- V: returns 1 only when every step succeeded; a failed allocation leaves the global null and returns 0.

## State touched

- Calls: [GUICore_Ctor](GUICore_Ctor.md)
- Writes: [g_GUIFontSlots](../globals/g_GUIFontSlots.md), [g_UINameTable](../globals/g_UINameTable.md), [g_GUIFontTable](../globals/g_GUIFontTable.md), [g_GUIActorTable](../globals/g_GUIActorTable.md), [g_GUICore](../globals/g_GUICore.md)

## Notes

This is the only write of g_GUIFontTable byte +40 (the alternate glyph scale switch), and it writes 0.

## Open questions

None recorded.
