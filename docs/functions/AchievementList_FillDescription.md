# AchievementList_FillDescription

- **Address:** `0x14017B6FC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int64_t AchievementList_FillDescription(void *addon, uint32_t achievementKey, bool applyHideRule, ...)`
- **Callers:** 0x14017B59A
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the description text of the achievement list's detail panel.

## Behavior

- V: when the achievement is earned (achieved byte at manager +3343 + key, keys 1..0x32) or applyHideRule is 0, it fetches the Achievement row (195, cache qword_143CDA0A8) of the key and shows its string column at +0x18 (description; the string offset is stored relative to the column) in the panel's text slot.
- V: otherwise the text slot shows UI text 3255 (0xCB7) in place of the description.
- V: it also switches the panel's node between its 'Open' and 'Close' states.

## Open questions

None recorded.
