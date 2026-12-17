# SeadEvent_Switch

- **Address:** `0x1401D6F9C`
- **Area:** [Data access](../areas/data.md)
- **Prototype:** `void SeadEvent_Switch(int key, int a2, int on)`
- **Callers:** PauseManager_ApplyOn (0x1400B4A2C, on = 1), PauseManager_ApplyOff (0x1400B487E, on = 0), Movie_Start, EventControl_Reset, SceneState_Reset, Game_MainLoop, sub_1401D6988, Deployment_Start, Deployment_Finish
- **Callees:** NxdRegistry_Find, sub_1404FC230, sub_1404F9C30, sub_1404FC970, sub_1404FC8C0, sub_1404FC820, sub_1404FC9E0, sub_1404F9A00

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Switches a SEAD sound event on or off by a SeadEvent row key: starts the row's on-event, or ends it with the off-event, through a per-key player object.

## Behavior

- V: the table (99, cached in qword_143CDA588) is found with a call whose id operand is the cache global's low dword plus 99 (the cache-cookie form, call at 0x1401D6FD5; behaviour NxdFetchByCacheCookie).
- V: with on != 0: ensures a player object for the key exists (when none, allocates 8 bytes and creates one with sub_1404FC230 and sub_1404F9C30(player, row +8 string, 0)), then sends command 58 (sub_1404FC8C0) when sub_1404FC970 returns true for the player, else command 57 (sub_1404FC820).
- V: with on == 0: when a player exists it sends command 59 (sub_1404FC9E0) when sub_1404FC970 returns true, else loads the row's +0xC string into a new handle and sends 57 (sub_1404F9A00); then frees the player slot.
- V: sub_1404FC820 sends 57 when the object state byte is <= 1 or its subtype is 1; sub_1404FC8C0 sends 58 when the state is > 1, subtype 2 and object +8 != 3; sub_1404FC9E0 sends 59 when the state is > 1, subtype 2 and object +8 == 3.
- V: so +8 names the event played on the on-switch and +0xC the event played on the off-switch when the player is not in the second state; +0 and +4 are never read.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md)

## Referenced by

- Called by: [Deployment_Start](Deployment_Start.md), [SoundManager_Update](SoundManager_Update.md)
- Observed behaviours: [NxdFetchByCacheCookie](../behaviors/NxdFetchByCacheCookie.md), [RenderPresentationTablesNeverHoldTheirKey](../behaviors/RenderPresentationTablesNeverHoldTheirKey.md), [SeadConfigMixer](../behaviors/SeadConfigMixer.md)

## Open questions

None recorded.
