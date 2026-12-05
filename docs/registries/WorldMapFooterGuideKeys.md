# WorldMapFooterGuideKeys

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [WorldMap_GuideKeyForCursor](../functions/WorldMap_GuideKeyForCursor.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The UIButtonGuide keys WorldMap_GuideKeyForCursor returns for the world-map footer, by what is under the cursor.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="entersettlement"></a>3009 | `EnterSettlement` |  | V | 'Enter Settlement'. |
| <a id="entermidlightsdeep"></a>3013 | `EnterMidlightsDeep` |  | V | Location 22, not Ramza's. |
| <a id="progressstory"></a>3014 | `ProgressStory` |  | V | An event waits at Ramza's location and its EventId no_story_prompt byte is 0. |
| <a id="situation1100met"></a>3016 | `Situation1100Met` |  | V | Situation 1100 met (the last choice at Ramza's location). |
| <a id="searchforenemies"></a>3018 | `SearchForEnemies` |  | V | The location's state 1. |
| <a id="locationstate2"></a>3012 | `LocationState2` |  | V | The location's state 2 (not labelled here). |
| <a id="beyondmapnotmet"></a>3019 | `BeyondMapNotMet` |  | V | A location above 47 with situation 1100 not met. |
| <a id="otherlocationstate"></a>3020 | `OtherLocationState` |  | V | Another location whose state is 1 or 2. |
| <a id="otherlocationalt"></a>3021 | `OtherLocationAlt` |  | V | Another location, otherwise (one of two). |
| <a id="beyondmapmet"></a>3022 | `BeyondMapMet` |  | V | A location above 47 with situation 1100 met. |
| <a id="otherlocationalt2"></a>3023 | `OtherLocationAlt2` |  | V | Another location, otherwise (the other of two). |

## Behavior

- V: for another location than Ramza's: 3020 when its state is 1 or 2, else 3023 or 3021 (the choice between those two was not recorded).

## Notes

Names are ours except where the notes quote the footer text.

## Open questions

? which condition separates 3021 from 3023.
