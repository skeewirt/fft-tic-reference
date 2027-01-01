# BookShelf_OnAction

- **Address:** `0x140165C18`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BookShelf_OnAction(void *agent, void *screen, int action, unsigned int value)`
- **Callers:** a vtable slot; no direct call
- **Callees:** BookShelf_AskBookmark, BookShelf_Build, Book_ShowGuide, NovelReader_Open, Input_PauseFor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Carries out what the player does on the shelf.

## Behavior

- V: 0 closes the shelf. 1 opens the book with the number value: a book below 5 with a bookmark (its word of g_BookProgressWords above 0) is asked about first (BookShelf_AskBookmark), any other opens at once. 2 shows the guide (Book_ShowGuide).
- V: the question's answers: 3 from the beginning, 4 from the bookmark (NovelReader_Open with resume 1), 5 neither. 65537: the layout is there, BookShelf_Build.
- V: the book asked about is kept at agent +88.

## State touched

- Calls: [BookShelf_AskBookmark](BookShelf_AskBookmark.md), [BookShelf_Build](BookShelf_Build.md), [Book_ShowGuide](Book_ShowGuide.md), [NovelReader_Open](NovelReader_Open.md), [Input_PauseFor](Input_PauseFor.md)

## Notes

Name is ours (was sub_140165C18).

## Open questions

None recorded.
