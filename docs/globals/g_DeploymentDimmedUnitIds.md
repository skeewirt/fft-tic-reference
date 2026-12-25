# g_DeploymentDimmedUnitIds

- **Kind:** global
- **Address:** `0x1437A02D0`
- **Type:** `battle ui`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

21 dwords: the event unit ids (unit +401) of the battle units whose flag dword +504 has bit 1 (OverrideEntryData deployment_dimmed), filled by Deployment_Start (-1 = none), faded dark at deployment start and back at its end

## Referenced by

- Observed behaviours: [DeploymentDimmedUnitsAreSkippedByTheCursor](../behaviors/DeploymentDimmedUnitsAreSkippedByTheCursor.md), [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md)
- Read by: [Deployment_Finish](../functions/Deployment_Finish.md)
- Written by: [Deployment_Start](../functions/Deployment_Start.md)

## Open questions

None recorded.
