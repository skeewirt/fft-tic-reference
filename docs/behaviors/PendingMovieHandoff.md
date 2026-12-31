# PendingMovieHandoff

- **Kind:** observed behaviour
- **Scope:** engine (movie playback)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [PendingMovie_Select](../functions/PendingMovie_Select.md), [PendingMovie_Commit](../functions/PendingMovie_Commit.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A movie chosen from the PSPMovieFile table waits in a one-byte slot until the movie-start state takes it.

## Behavior

- V: PendingMovie_Select stores the low byte of the movie value of the row (movie or movie_shop by the shop-mode gate) in the pending byte (0xFF = none).
- V: PendingMovie_Commit moves it to the high dword of dword_142E7FB00, copies dword_140808B28 into dword_142E7FB08 and clears the slot.
- V: EventChain_Find looks an event up in the nine pairs (event, movie key) at 0x1406848F0: 3 -> 2, 59 -> 3, 89 -> 4, 137 -> 5, 171 -> 6, 254 -> 7, 344 -> 8, 586 -> 14, 588 -> 15; it is asked only while g_ChronicleReplayFlag is set, so these events show their movie in a replay from the Chronicle and run their script in the story.

## Open questions

? the consumer of dword_142E7FB00.
