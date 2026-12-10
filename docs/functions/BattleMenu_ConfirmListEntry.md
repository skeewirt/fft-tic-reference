# BattleMenu_ConfirmListEntry

- **Address:** `0x140237CD0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleMenu_ConfirmListEntry(void)`
- **Callers:** Started as a scene task by the list code (no direct caller)
- **Callees:** sub_140237A10, SceneTask_Start, SceneTask_WaitFrame, SceneTask_WaitEnded, SceneTask_Terminate, sub_14023286C (started as a task)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs when the player confirms an entry of a battle command's list (an ability, an item, ...): decides whether the entry may be used now and, if not, which refusal to show; shows it through the battle message window and ends.

## Behavior

- V: the entry is the menu block's cursor row (word +0x158 of g_BattleMenuBlock). It reads the entry's cost byte (list object +492), its flag byte (+656, bit 0x02 = the spell is stopped by Silence), its copied charge-time byte (+820, 0xFF read as 0) and the list's flag word (through the block's pointer at 0x1407831D8). The acting unit is the slot in the high word of dword_1407DCF98 (its MP word +0x34, its status byte +0x62).
- V: the list kind is dword_142FF8264 (0 for an ability list). On an ability list with the unit's MP below the cost: with no charge time the refusal is text token 0x1008 (message row 2008, "Ability could not be used due to insufficient MP."); with a charge time it is code 0x800A, a prompt that names the ability (message object +0x4188 = 6, +0x418C = the ability).
- V: a Silenced unit (+0x62 bit 0x08) and a spell (flag bit 0x02): token 0x1009 (row 2009, Silence) without a charge time, prompt code 0x8013 with one.
- V: kinds 1, 2 and 7 (item lists) with a non-zero list flag word give tokens 0x100B, 0x100C and 0x100D (rows 2011 none in inventory, 2012 cannot throw, 2013 none of this katana).
- V: all paths meet at 0x140237E13 with the chosen code in ebx. A non-zero code is written to the menu block +0xC24 (word +3108) and shown by starting the scene task sub_14023286C, whose message rows with the error_banner byte set show as the timed red banner (CMesId_IsErrorBanner, ErrorBanner_Show). The prompt codes wait for the player's answer.
- V: tokens are pool << 11 | (row % 1000): row 2008 = pool 2, id 8 (see the registry BattleMsgKindBase and BattleMsg_IdFromDescriptor for the pools).

## State touched

- Calls: [SceneTask_Start](SceneTask_Start.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [SceneTask_WaitEnded](SceneTask_WaitEnded.md), [SceneTask_Terminate](SceneTask_Terminate.md)
- Reads: [g_ListObject](../globals/g_ListObject.md), [g_BattleUnitTable](../globals/g_BattleUnitTable.md)
- Writes: [g_BattleMsgObject](../globals/g_BattleMsgObject.md)

## Referenced by

- Observed behaviours: [AbilityRefusalBanners](../behaviors/AbilityRefusalBanners.md)

## Notes

sub_14023286C is started as a task (its address is passed to SceneTask_Start), not called directly. Named 2026-12-11 (before: sub_140237CD0; the name is ours). The older reading (a kind-6 preview of the highlighted cell) was wrong. 724 bytes. Twin over the second menu family's globals: BattleMenuB_ConfirmListEntry.

## Open questions

None recorded.
