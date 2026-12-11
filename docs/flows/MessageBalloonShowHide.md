# MessageBalloonShowHide

- **Kind:** flow
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a message balloon is shown and hidden by its MessageWindowAnimationType row: the hide state runs out, then the show state starts, and the text loop can force a render flush.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1"></a>1 | [MessageWindowAnimation_DurationFrames](../functions/MessageWindowAnimation_DurationFrames.md) | V | The row's duration in seconds times 60 is the number of frames to wait. |
| <a id="2"></a>2 | [MessageWindow_SwitchAnimationState](../functions/MessageWindow_SwitchAnimationState.md) | V | Called with the hide argument: stops the show state, plays the row's hide state (+8), when the row's animate byte (+0x18) is non-zero. |
| <a id="3"></a>3 | [MessageWindow_StateB_IsPlaying](../functions/MessageWindow_StateB_IsPlaying.md) | V | The hide-wait loop runs one frame per step while the duration counter is above 0 or the hide state is playing (EventMessage_ShowBalloon 0x140223535). |
| <a id="4"></a>4 | [MessageWindow_SwitchAnimationState](../functions/MessageWindow_SwitchAnimationState.md) | V | Called with 0: stops the hide state and plays the show state (+4). |
| <a id="5"></a>5 | [MessageWindow_StateA_IsPlaying](../functions/MessageWindow_StateA_IsPlaying.md) | V | The balloon waits while the show state plays after the window is set up. |
| <a id="6"></a>6 | [MessageWindowAnimation_ForceDrawFlag](../functions/MessageWindowAnimation_ForceDrawFlag.md) | V | During the text loop a non-zero force_draw byte (+0x19) forces the render-queue drain branch, as fast-forward does. |
| <a id="7"></a>7 | [MessageWindow_PlayTalkAnimation](../functions/MessageWindow_PlayTalkAnimation.md) | V | The speaker's face part plays 'Talk_B' unless a talk state already plays, and the row's speed (+0x14) goes to the talk nodes. |

## Behavior

- V: the second balloon routine sub_1402DA018 uses the same duration (0x1402DA573) and force-draw (0x1402DA57D) readers.

## Open questions

? whether the force_draw flag changes timing as well as drawing.
