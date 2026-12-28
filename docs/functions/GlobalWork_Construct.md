# GlobalWork_Construct

- **Address:** `0x1401E88D4`
- **Area:** [Application and startup](../areas/app-startup.md)
- **Prototype:** `void *GlobalWork_Construct(void *work)`
- **Callers:** sub_1400B532C
- **Callees:** sub_140062D58

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructor of ffto::Game::GlobalWork.

## Behavior

- V: sets the vftable, builds the list and the table it holds and writes -1 to the dword at +0x80.
- V: +0x80 is the save slot a New Game+ is carried over from; ScenarioSetup_ApplyRecord reads it at the first scene setup of a new game and writes -1 back.

## Notes

Was sub_1401E88D4.

## Open questions

None recorded.
