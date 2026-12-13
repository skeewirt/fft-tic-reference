# StoryStepCountsTheStoryScenes

- **Kind:** observed behaviour
- **Scope:** engine (story event scripts)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventScript_Run](../functions/EventScript_Run.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Event variable 110, the story step, is set by the stock Enhanced story scripts one value per story scene: each such script clears it (opcode 0xBE) and adds a fixed number (opcode 0xB0), from 1 in event 12 up to 53 in event 457, and 99 in event 327 (the ending's scene). No script adds to it relative to its old value.

## Behavior

- M: walked with the game's operand-length table, all 560 stock Enhanced scripts end cleanly; 112 instructions change variable 110, every one a clear followed by an add of a constant in the same script.
- M: event -> value: 12 -> 1, 14 -> 2, 25 -> 3, 29 -> 4, 32 -> 5, 38 -> 6, 43 -> 7, 45 -> 8, 54 -> 9, 58 -> 10, 60 -> 11, 67 -> 12, 77 -> 13, 90 -> 14, 117 -> 15, 120 -> 16, 127 -> 17, 138 -> 18, 147 -> 19, 149 -> 20, 154 -> 21, 158 -> 22, 163 -> 23, 165 -> 24, 170 -> 25, 172 -> 26, 174 -> 27, 179 -> 28, 190 -> 29, 201 -> 30, 203 -> 31, 209 -> 32, 224 -> 33, 231 -> 34, 249 -> 35, 252 and 253 -> 36, 255 -> 37, 260 -> 38, 270 -> 39, 273 -> 40, 298 -> 41, 334 -> 42, 340 -> 43, 343 -> 44, 352 -> 45, 356 and 358 -> 46, 376 -> 47, 379 -> 48, 382 -> 49, 427 -> 50, 430 -> 51, 440 -> 52, 457 -> 53, 327 -> 99.
- M: through nxd.ScenarioId and nxd.ScionFiles each of these events names its dialogue file, except 334, 343, 379 and 382 (no row): event 12 the end of the Gariland battle (scenario0070), 90 the Ziekden Fortress explosion (scenario0445), 327 the closing scene of Ramza and Alma (scenario2020); events 32, 67, 120, 127, 163, 179, 273, 334, 340, 343, 356, 379, 382 and 440 are events of the story battle of the same place (the battle's own event list).
- I: the value grows with the story in the order the scenes play (event numbers do not always), so a condition 'story step at least N' holds from scene N on.

## Open questions

? whether any code reads variable 110 besides event scripts (the shop list reads variable 111, not 110).
