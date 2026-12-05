# CollectionEntryToScreenLists

- **Kind:** flow
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a Collection row becomes a listed, drawn and detailed entry on the Collection screen.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 obtain"></a>1 obtain | [Collection_AnyObtained](../functions/Collection_AnyObtained.md) | V | A row counts as obtained when the scene variable named by its event_var reads non-zero; the menu entry exists once any row does. |
| <a id="2 list"></a>2 list | [CollectionLists_Build](../functions/CollectionLists_Build.md) | V | Each obtained row id and its sort_order go into the list of its category (two lists); each list is sorted by sort_order. |
| <a id="3 draw"></a>3 draw | [CollectionList_DrawRow](../functions/CollectionList_DrawRow.md) | V | Each list row looks the row up by id and shows its name and list_image frame. |
| <a id="4 detail"></a>4 detail | [CollectionDetail_Fill](../functions/CollectionDetail_Fill.md) | V | The focused entry's name, description and icon fill the detail panel; the tab picks the 'Treasure' or 'Unexplored' state. |

## Behavior

- V: the menu entry's complete mark (MenuEntry_UpdateCompleteMark) is set when every row is obtained.

## Open questions

None recorded.
