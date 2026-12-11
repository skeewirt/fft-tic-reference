# AchievementList_IsRowHidden

- **Address:** `0x14017B6AC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool AchievementList_IsRowHidden(void *addon, uint32_t row, bool applyHideByte)`
- **Callers:** 0x14017ADE4, 0x14017B4C0, 0x14017B4EE
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether an achievement list row must show placeholder texts instead of its name and description.

## Behavior

- V: returns 1 for a row past the descriptor count (+1032). Otherwise it reads the descriptor's achievement key at +1040 + 24 * row and the achieved byte at manager +3343 + key (keys 1..0x32).
- V: an earned achievement returns 0. An unearned one returns 1 when applyHideByte is set, and the descriptor's hide_until_earned byte (+20) when it is clear.

## Open questions

None recorded.
