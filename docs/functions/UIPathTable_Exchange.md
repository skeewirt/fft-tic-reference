# UIPathTable_Exchange

- **Address:** `0x1403DBB00`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool UIPathTable_Exchange(char *out, int, int, const char *path, int, unsigned from, unsigned to)`
- **Callers:** GUIFontSlots_AcquireTexturePart
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Swaps a resource path for the variant of the same path used on another platform, using the UIFilePathExchange rows.

## Behavior

- V: for each row of table 125 it takes the string list at row +4 (0x1403DBB4F); when the caller's path equals list[list[from]] it copies list[list[to]] into the 256-byte output and returns true.
- V: from and to are indexes into the list; GUIFontSlots_AcquireTexturePart passes the platform index at its object +424 as 'to' and 0 as 'from'.
- I: the list rows hold one path per platform (six platform variants seen), so the call turns the first (default) path into the running platform's path.

## Open questions

None recorded.
