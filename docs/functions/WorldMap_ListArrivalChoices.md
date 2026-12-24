# WorldMap_ListArrivalChoices

- **Address:** `0x140344A64`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int WorldMap_ListArrivalChoices(int place, int *texts)`
- **Callers:** WorldWalk_RunTask (the end of a walk)
- **Callees:** EventVar_Read, SettlementEvent_EvaluateConditions

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists what a place offers the party that has just arrived for the first time.

## Behavior

- V: -1 for place 20; 0 when event variable 615 + place (been there) is not 0 or no settlement action of mask 4 answers at the party's place (0x140D493E8).
- V: the answers are the dwords at 0x140D493BC (up to 4, 0 ends them). One alone gives its text (answer + 43007) and 1; of several, those whose event variable 658 + byte_140684FF0[answer - 1] is 0 are listed, at most 5, and the count is returned.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [SettlementEvent_EvaluateConditions](SettlementEvent_EvaluateConditions.md)

## Open questions

None recorded.
