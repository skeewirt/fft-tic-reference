# AchievementList_FillRow

- **Address:** `0x14017B20C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AchievementList_FillRow(void *addon, ..., uint64_t row)`
- **Callers:** not recorded
- **Callees:** Achievement_GetTelemetryName

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills one row of the achievement list from its descriptor.

## Behavior

- V: row must be below the descriptor count (+1032) and the row widget count (+2240); reads descriptor[0] (achievement key), descriptor +16 (icon key, passed to GuiImage_SetIconById) and byte +20 (hide_until_earned) from the copy at addon +1040.
- V: when the hide byte rule applies (the achievement is not earned) the name text slot is set to UI text 3253 instead of the name; the icon key 800 is used when the row has no descriptor or the achievement is not earned.
- V: the name comes from Achievement_GetTelemetryName (sub_1400DF6D4).

## State touched

- Calls: [Achievement_GetTelemetryName](Achievement_GetTelemetryName.md)

## Open questions

None recorded.
