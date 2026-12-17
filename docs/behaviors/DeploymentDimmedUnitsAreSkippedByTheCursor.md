# DeploymentDimmedUnitsAreSkippedByTheCursor

- **Kind:** observed behaviour
- **Scope:** engine (deployment screen, OverrideEntryData deployment_dimmed)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Deployment_Start](../functions/Deployment_Start.md), [EventFade_ApplyToUnitGroup](../functions/EventFade_ApplyToUnitGroup.md), [Deployment_Finish](../functions/Deployment_Finish.md), [sub_1401F5AFC](../functions/sub_1401F5AFC.md), [g_DeploymentDimmedUnitIds](../globals/g_DeploymentDimmedUnitIds.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Units flagged by OverrideEntryData deployment_dimmed are faded dark when deployment starts and back when it ends, and the deployment cursor ignores them.

## Behavior

- V: Deployment_Start lists the event unit ids (+401) of the units with +504 bit 1 in g_DeploymentDimmedUnitIds and counts them.
- V: sub_140210AF0 (state 83) fades them with change -31 per channel (mode 0); Deployment_Finish (state 84) fades them back (mode 4, change 0).
- V: sub_1401F5AFC answers 1 for such a unit, which makes the callers treat the cursor's tile as holding no unit.
- I: 'dark' is the effect of -31 on each channel.

## Open questions

? sub_1401FFA98 (a caller of sub_1401F5AFC) was not read.
