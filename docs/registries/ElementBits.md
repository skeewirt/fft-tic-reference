# ElementBits

- **Kind:** registry
- **Area:** [Battle](../areas/battle.md)
- **Resolved by:** [Formula_ElementAffinity](../functions/Formula_ElementAffinity.md), [JobTableRow](../structs/JobTableRow.md), [UnitWorkRecord](../structs/UnitWorkRecord.md), [ItemWeaponRecord](../structs/ItemWeaponRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The bit of each of the eight elements in an element mask (one byte). The same bits are used by an ability's element (ability action row `action_element`), by the four element sets of a job row and the five of an equipment attribute record, and by the unit work masks absorb / null / half / weak at +0x76..+0x79, which `Formula_ElementAffinity` tests against the attack's element. The element byte of a weapon record uses them too: the stock weapons named for an element carry its bit (Flame Rod 0x80, Thunder Rod 0x40, Ice Rod 0x20, Air Knife 0x10, Snowmelt Bomb 0x04, Holy Lance 0x02).

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="fire"></a>128 | `Fire` | `0x80` | V | Formula_ElementAffinity doubles a hit whose element has bit 0x80 when the target has status 16 (Oil); the game's Fire and Fira abilities carry 0x80. |
| <a id="lightning"></a>64 | `Lightning` | `0x40` | V | The game's Thunder and Thundara abilities carry 0x40. |
| <a id="ice"></a>32 | `Ice` | `0x20` | V | The game's Blizzard and Blizzara abilities carry 0x20. |
| <a id="wind"></a>16 | `Wind` | `0x10` | V | The game's Tornado ability carries 0x10. |
| <a id="earth"></a>8 | `Earth` | `0x08` | V | The game's Quake ability carries 0x08. |
| <a id="water"></a>4 | `Water` | `0x04` | V | The game's Torrent and Water Anima abilities carry 0x04. |
| <a id="holy"></a>2 | `Holy` | `0x02` | V | The game's Holy ability carries 0x02. |
| <a id="dark"></a>1 | `Dark` | `0x01` | V | The game's Shadowblade, Unholy Darkness and Dark Whisper abilities carry 0x01. |

## Open questions

None recorded.
