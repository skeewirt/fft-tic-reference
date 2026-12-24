# ErrandTownIsAByte

- **Kind:** observed behaviour
- **Scope:** engine (errands)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [Errand_Start](../functions/Errand_Start.md), [Errand_GetTownState](../functions/Errand_GetTownState.md), [Errand_BuildBoard](../functions/Errand_BuildBoard.md), [TavernMenu_BuildItems](../functions/TavernMenu_BuildItems.md), [sub_14036E5DC](../functions/sub_14036E5DC.md), [sub_1402CCEE0](../functions/sub_1402CCEE0.md), [sub_14039DA58](../functions/sub_14039DA58.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An errand under way remembers the town it was sent from in one byte.

## Behavior

- V: Errand_Start writes the low byte of the party's place (0x140D493E8) to +4 of the new 9-byte entry of g_ErrandActive.
- V: Errand_GetTownState, Errand_BuildBoard and TavernMenu_BuildItems compare that byte with a place's whole number; sub_14036E5DC counts it for places up to 46; sub_1402CCEE0 and sub_14039DA58 (days passing) refresh the place it names when the errand is done.

## Open questions

None recorded.
