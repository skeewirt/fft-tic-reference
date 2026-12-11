# AchievementTelemetryDescriptor

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One 24-byte descriptor of the achievement manager: pairs an Achievement row with its TelemetryAchievement-en row and carries the few telemetry fields the achievement code and the achievement list use. Built by Achievement_LookupTelemetryRow into the array at GameAchievementManager +32 (count at +24, at most 50).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="achievement_key"></a>`0x0` | achievement_key | `int32` | V | Key of the Achievement row; read by every consumer. |
| <a id="telemetry_key"></a>`0x4` | telemetry_key | `int32` | V | Achievement column telemetry_achievement: key of the TelemetryAchievement-en row. |
| <a id="telemetry_field_1c"></a>`0x8` | telemetry_field_1c | `int32` | V | Copy of TelemetryAchievement-en +0x1C; no reader found. |
| <a id="quantity_text_id"></a>`0xC` | quantity_text_id | `int32` | V | Text id made from the row's quantity_text string (+0x2C); read by AchievementManager_MergeTelemetryState. |
| <a id="icon_id"></a>`0x10` | icon_id | `int32` | V | Copy of TelemetryAchievement-en icon_id (+0x38); the achievement list passes it to GuiImage_SetIconById. |
| <a id="hide_until_earned"></a>`0x14` | hide_until_earned | `uint8` | V | Copy of TelemetryAchievement-en hide_until_earned (+0x3C): non-zero hides the name and description until earned. |
| <a id="telemetry_byte_3d"></a>`0x15` | telemetry_byte_3d | `uint8` | V | Copy of TelemetryAchievement-en +0x3D; no reader found. |

## Behavior

- V: AchievementManager_LoadTelemetryLinks reads +0 and +4; AchievementManager_ForEachDescriptorB reads +0 and +4; AchievementManager_MergeTelemetryState reads +0, +4 and +0x0C of the telemetry row; the achievement list reads +0, +16 and +20.

## Notes

Function sheets: Achievement_LookupTelemetryRow, AchievementManager_LoadTelemetryLinks, AchievementList_FillRow.

## Open questions

? what descriptor +8 and +21 are for.
