# tbl_AbilityEventPairs

- **Kind:** global
- **Address:** `0x14071F090`
- **Area:** [Unit data](../areas/unit-data.md)
- **Type:** `data`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Pairs of a character byte (signed word, -1 ends the list) and a scene variable (word), 15 pairs: when a unit is dismissed on the Status screen, JobChange_PreviewScreenStep writes 12 into the variable of every pair whose byte is the unit's character byte. The name predates this reading: the pairs are characters, not abilities.

## Referenced by

- Read by: [JobChange_PreviewScreenStep](../functions/JobChange_PreviewScreenStep.md)

## Open questions

None recorded.
