# g_AiReachRows

- **Kind:** global
- **Address:** `0x141872114`
- **Type:** `battle ai`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

uint16[3][2][18]: tiles as the AI counts them, a bit 0x8000 >> x in a word for each row y (18) and level (2). Set 0: where the acting unit could stand (Ai_BuildReachRows); set 1 and set 2 (set 0 without set 1) are made by Ai_PlanApproach. Only x 0 to 15 and y 0 to 17 have a place.

## Referenced by

- Observed behaviours: [AiSeesSixteenColumnsAndEighteenRows](../behaviors/AiSeesSixteenColumnsAndEighteenRows.md), [AiTileStorageIsSixteenBySixteen](../behaviors/AiTileStorageIsSixteenBySixteen.md)

## Open questions

None recorded.
