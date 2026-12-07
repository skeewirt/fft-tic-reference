# EventSpritesInStockScripts

- **Kind:** observed behaviour
- **Scope:** engine (event scripts)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventSprite_LoadTask](../functions/EventSprite_LoadTask.md), [EventSprite_ApplyPalette](../functions/EventSprite_ApplyPalette.md), [EvtchrBlock](../formats/EvtchrBlock.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the stock enhanced event scripts use event character sprites: always opcode 0x58 (load) followed by 0x59 (show), often 0x7F (palette); 33 of the events are story battle scenes.

## Behavior

- V (game data, 560 scripts walked with the game's instruction lengths, 2026-12-06): 110 scripts use the opcodes: 0x58 144 times, 0x59 144, 0x7F 136, 0x5A 6, 0x5B 4; 0x5C and 0x5D never.
- V (game data): 131 blocks are loaded; 10, 16, 111, 120, 121, 122 and 137..142 never are.
- V (game data): 33 of the scripts are events of story battles; block 89 is loaded only by battle events: 113, 288, 399, 439, 440, 487 and 491 (the battles of the Riovanes Castle keep, the Limberry Castle undercroft, the Eagrose Castle keep, the Nelveska Temple and the end) and in event 321 (the Airship Graveyard) on page 0.

## Notes

Page 1 is the usual one (0x58 with side 1); page 0 is used where two blocks show together (for example events 43, 54, 58, 79, 219).

## Open questions

None recorded.
