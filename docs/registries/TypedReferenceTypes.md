# TypedReferenceTypes

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [Announce_Raise](../functions/Announce_Raise.md), [AnnounceBanner_Show](../functions/AnnounceBanner_Show.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The type codes seen in the typed references of UI table rows (a u16 type followed by an i32 id), as the announcement code reads them.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="uitextline"></a>27 | `UiTextLine` |  | V | The id is a line of the UI text table; AnnounceBanner_Show sets the text node from it. |
| <a id="sedefinekey"></a>104 | `SeDefineKey` |  | V | The id is a SeDefine key (a UI sound); Announce_Raise plays it. |
| <a id="messagesampleline"></a>171 | `MessageSampleLine` |  | V | The id is a line of C_Mes_Id_Sample (table 172), expanded by BattleMsg_TextFromDescriptor. |

## Notes

Only the codes the announcement functions test are listed.

## Open questions

? the other codes of the type word.
