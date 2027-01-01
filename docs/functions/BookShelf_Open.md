# BookShelf_Open

- **Address:** `0x140165AAC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 BookShelf_Open(void *agent, void *owner)`
- **Callers:** sub_140162F00
- **Callees:** Book_IsAvailable, UIAgent_AttachAddon, UIAddon_LoadByRow, NxdRegistry_Find

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the Reading Materials shelf and takes the new marks off its books.

## Behavior

- V: when the shelf is not open: keeps owner at +72, makes the shelf's screen (1,472 bytes, kept at +80) and loads layout row 211.
- V: for every book that is available (Book_IsAvailable over the rows of nxd.Book by place) it clears the byte at g_GameUIManager + 6660 + id: the book's new mark. Five bytes: the next list of marks begins at +6666.

## State touched

- Calls: [Book_IsAvailable](Book_IsAvailable.md), [UIAgent_AttachAddon](UIAgent_AttachAddon.md), [UIAddon_LoadByRow](UIAddon_LoadByRow.md), [NxdRegistry_Find](NxdRegistry_Find.md)

## Notes

Name is ours (was sub_140165AAC).

## Open questions

None recorded.
