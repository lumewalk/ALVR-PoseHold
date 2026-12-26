# Follow-up tasks after physical controller fix

These tasks are intentionally deferred until physical controller tracking and input work correctly on Quest 3S.

## 1. Left-hand pinch to open SteamVR Dashboard

- [ ] Implement and test a left-hand pinch gesture that opens the SteamVR Dashboard.
- Verify that the gesture is detected reliably with optical hand tracking.
- Ensure it does not interfere with normal hand tracking, controller handoff, or Pose Hold.
- Test in SteamVR and VRChat.

## 2. Investigate and fix startup interference during decoding

- [ ] Investigate the visual/interference artifacts or disruptions reported during the first few seconds after entering a game.
- The suspected area is the video decoding/stream startup path, but the root cause is not confirmed.
- Capture logs and determine whether the issue is in decoding, frame delivery, stream initialization, or another part of the pipeline.
- Implement a fix only after identifying the cause, then verify that the stream stabilizes cleanly when entering a game.

## Current priority

1. Finish fixing and validating physical Quest 3S Touch Plus controller tracking and button input.
2. Implement the left-hand pinch gesture for the SteamVR Dashboard.
3. Diagnose and fix the brief startup interference observed during game entry.

Preserve the currently working optical hand tracking and Pose Hold freeze behavior throughout these changes.
