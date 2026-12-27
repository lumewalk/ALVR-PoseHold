# ALVR Pose Hold

[![Build](https://github.com/lumewalk/ALVR-PoseHold/actions/workflows/pose-hold-windows.yml/badge.svg?branch=pose-hold)](https://github.com/lumewalk/ALVR-PoseHold/actions/workflows/pose-hold-windows.yml)

An experimental [ALVR](https://github.com/alvr-org/ALVR) fork focused on optical hand tracking continuity and Meta Quest Touch Plus controller support.

**This is an independent community fork, not an official ALVR release.** It is currently developed and tested primarily on Meta Quest 3S with ALVR Server 20.14.1.

## What this fork adds

- **Pose Hold for optical hands.** Keeps the last valid tracked hand pose when fresh optical hand-joint data temporarily becomes unavailable, instead of allowing an invalid sample to pull the virtual hand away.
- **Meta Quest Touch Plus controller support.** Adds the Touch Plus OpenXR interaction profile and controller input handling needed by the Quest 3S.
- **Bidirectional hand/controller handoff.** Optical hand tracking and physical Touch Plus controllers can take over from one another.
- **SteamVR Menu gesture.** The existing left thumb + little finger gesture invokes the Menu action. This mapping is intentionally left unchanged.

These behaviors have been confirmed in a Quest 3S test setup. The current diagnostic build compiles successfully for both Windows and Android; test the exact build on your own setup before relying on it.

## Compatibility

| Component | Status |
| --- | --- |
| Meta Quest 3S | Primary test device |
| Meta Touch Plus controllers | Tested |
| Optical hand tracking | Tested |
| ALVR Server 20.14.1 | Target version |
| SteamVR on Windows | Test environment |
| Other Quest headsets / ALVR versions | Not yet verified |

Do not assume that the Windows driver built for ALVR 20.14.1 is compatible with ALVR 21 nightly or other ALVR versions.

## Network troubleshooting

In one Quest 3S test setup, severe video artifacts and stream instability were observed while using wireless UDP. Switching ALVR's streaming protocol from **UDP to TCP** eliminated the artifacts in that setup.

This points to a network/UDP transport issue rather than a defect specific to the Pose Hold DLL or Android APK. However, this is a result from one setup, not proof that UDP is unreliable for all users or routers. The fork's DLL and APK were not changed to address this behavior.

**Troubleshooting tip:** If you experience corrupted video, severe artifacts, or stream dropouts over Wi-Fi, try changing ALVR's streaming protocol to TCP and compare. TCP may trade some latency for more reliable delivery, so choose the protocol that works best for your network and latency requirements.

If the problem persists on TCP, include the ALVR server log and Android client log from the same test session. The client/server video diagnostics in this build can help narrow down where the stream is interrupted.

## Downloads

The latest successful CI build is available from [GitHub Actions run #33](https://github.com/lumewalk/ALVR-PoseHold/actions/runs/51887253792).

That run produces two artifacts:

- `alvr-pose-hold-client-android` — Android client APK for Quest.
- `alvr-pose-hold-driver-windows` — Windows OpenVR driver DLL.

**Actions artifacts are temporary build outputs, not permanent release downloads.** A tagged GitHub Release with attached binaries should be used for long-term distribution.

## Installation

Use the Android client and Windows driver from the **same workflow run**. This build targets ALVR Server **20.14.1**.

1. Install and launch the matching ALVR 20.14.1 Windows server. Close ALVR and SteamVR before replacing the driver.
2. Back up the existing file `driver_alvr_server.dll` from the ALVR installation's `bin\win64` directory.
3. Extract `alvr-pose-hold-driver-windows` and replace the server's `bin\win64\driver_alvr_server.dll` with the DLL from that artifact.
4. Enable Quest developer mode and USB debugging, connect the headset, and verify that it appears in `adb devices`.
5. Install the APK from `alvr-pose-hold-client-android`:

   ```powershell
   adb install -r .\alvr_client_android.apk
   ```

6. Start ALVR Server and SteamVR, connect the Quest, and test hand tracking and controller handoff.

The Android package ID is `alvr.client.posehold` (app label: **ALVR Pose Hold**).

To roll back, close ALVR and restore the original DLL backup, then reinstall the previous Android client APK if needed.

## Build

The workflow in [`.github/workflows/pose-hold-windows.yml`](.github/workflows/pose-hold-windows.yml) builds the Android client APK and Windows driver as separate jobs and uploads both artifacts.

## Contributing and bug reports

Bug reports are especially useful when they include:

- Headset model and ALVR server version.
- Whether the issue occurs in the SteamVR environment, in a game, or during the transition.
- The exact steps to reproduce it.
- ALVR server log and Android client log from the same test session.

Please separate confirmed behavior from assumptions in reports. This fork is still experimental, and regressions are possible.

## License and upstream

This project is based on [ALVR](https://github.com/alvr-org/ALVR) and retains the MIT license and upstream copyright notices in [LICENSE](LICENSE). Changes in this fork are distributed under the repository's MIT license.
