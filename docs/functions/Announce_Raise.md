# Announce_Raise

- **Address:** `0x14015255C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Announce_Raise(void *owner, int key, void *args)`
- **Callers:** one caller at 0x1401524F9
- **Callees:** UITable_GetRowByKey, AnnounceBanner_Show, SeDefine_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Raises an announcement from a UIAnnounce row: shows the banner and plays the row's sound.

## Behavior

- V: row = UITable_GetRowByKey(0x44, key); when its kind (+0x8) is 3 or 10, AnnounceBanner_Show(owner +72, key, args, kind) runs.
- V: then, when the dword +0x10 is non-zero and the word +0xC is 104, SeDefine_Play(+0x10).
- I: +0xC..+0x13 and +0x14..+0x1B are two typed references (u16 type + i32 id), not four i32 columns (read from the access widths at +0xC, +0x10 and +0x14; the range ends are not immediates).

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [AnnounceBanner_Show](AnnounceBanner_Show.md)

## Referenced by

- Called by: [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md)
- Resolves registries: [TypedReferenceTypes](../registries/TypedReferenceTypes.md)

## Notes

Typed-reference type codes seen: 104 = SeDefine key, 27 = UI text line, 171 = C_Mes_Id_Sample line.

## Open questions

None recorded.
