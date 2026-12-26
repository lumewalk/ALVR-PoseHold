# Follow-up tasks after physical controller fix

The Quest 3S Touch Plus controller handoff and Pose Hold freeze are confirmed working. Preserve them throughout further work.

## 1. Left-hand pinch for SteamVR Dashboard

- [x] Confirmed existing ALVR gesture: left thumb + little finger (pinky) invokes the Menu action.
- Keep this mapping unchanged. Do not repurpose the left thumb + index pinch.

## 2. Video stream stops completely when launching a game

- [ ] Diagnose why the picture disappears completely when a game is launched.
- This is not a brief visual glitch or a short burst of decoding artifacts.
- The issue has been observed twice. Restarting the ALVR client app on the headset is the only reported recovery.
- Determine which stage stops: PC encoder output, server network send, headset packet reception, MediaCodec input/output, ImageReader queue, or OpenXR rendering.
- Use time-windowed diagnostics to compare server NAL output/network sends with client packet reception, decoder input/output, and frame-queue consumption.
- Implement a behavior change only after identifying the failing stage; then verify that the stream remains live through game launch and that recovery works without restarting the headset app.

## Current priority

1. Diagnose and fix the complete video-stream loss triggered by game launch.
2. Re-test Pose Hold and bidirectional hand/controller switching after the video fix.

