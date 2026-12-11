# GameTelemetryManager

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The telemetry manager singleton (g_GameTelemetryManager): four interface vtables in its first 32 bytes, through which the platform telemetry code reads the telemetry tables.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="vtable_singleton"></a>`0x0` | vtable_singleton | `void*` | V | 0x140703158. |
| <a id="vtable_manager"></a>`0x8` | vtable_manager | `void*` | V | 0x140703168 (manager interface; readiness test sub_1400DF830 takes object +8). |
| <a id="vtable_data_accessor"></a>`0x10` | vtable_data_accessor | `void*` | V | 0x140703010: the telemetry data accessor (lists and descriptors of the events, objects, properties, stats and stat extractions). |
| <a id="vtable_achievement_accessor"></a>`0x18` | vtable_achievement_accessor | `void*` | V | 0x1407030E8: the achievement accessor (getters of TelemetryAchievement-en columns). |

## Behavior

- V: the destructor path replaces +24 with the AchievementNexAccessor vtable (0x140703EA0) and +16 with the DataTelemetryNexAccessor vtable (0x140703F10) before deleting, so the live object is built from those bases.
- V: the data accessor's methods (slot order from +0x18) are TelemetryObject_ListObjects, TelemetryObject_GetDescriptor, TelemetryEventDef_ListDefinitionEntries, TelemetryProperty_ListProperties, TelemetryProperty_GetDescriptor, TelemetryEvent_CollectValues, TelemetryEventDef_ListDefinitions, TelemetryEventDef_GetDescriptor, then two pure-call slots, TelemetryEvent_ListEvents, TelemetryEvent_GetDescriptor, TelemetryStat_ListStats, TelemetryStat_GetDescriptor, TelemetryStatExtraction_List, TelemetryStatExtraction_GetDescriptor, TelemetryObject_GetName.

## Referenced by

- Observed behaviours: [TelemetryAccessorsFeedTheEngineTelemetryDatabase](../behaviors/TelemetryAccessorsFeedTheEngineTelemetryDatabase.md), [TelemetryTablesAreListedByAccessors](../behaviors/TelemetryTablesAreListedByAccessors.md)

## Notes

Constructed by GameTelemetryManager_Construct.

## Open questions

None recorded.
