# BattleSound_SetStateParameter

- **Address:** `0x1401D72C4`
- **Area:** [Data access](../areas/data.md)
- **Prototype:** `void BattleSound_SetStateParameter(int key)`
- **Callers:** not recorded
- **Callees:** NxdRegistry_Find, sub_14009B298

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the sound system's battle state parameter from a SeadStateParameter key (twin of EventSound_SetStateParameter).

## Behavior

- V: gated by g_ShopModeGate == 1; stores the key at sound object +1316, fetches the SeadStateParameter row (table 235, cached in qword_143CDA590) and reads dword +8 with a convert-to-float (0x1401D7349) and calls sub_14009B298 on the sound manager with the name 'enhanced_battle_state' and that float.
- V: +0 and +4 of the row are never read.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md)

## Referenced by

- Called by: [GameSoundManager_InitBanks](GameSoundManager_InitBanks.md)
- Observed behaviours: [SoundTakeSelection](../behaviors/SoundTakeSelection.md)

## Open questions

None recorded.
