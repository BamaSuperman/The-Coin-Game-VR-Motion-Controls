# v1.3.0-preview.1 controller compatibility

This preview adds optional OpenXR bindings for more PC VR controllers. The native bridge is the only binary change from v1.2.3. The next arcade throwing and animation work is separate.

| Controllers | Preview bindings |
| --- | --- |
| Meta Quest 3 | Existing Oculus Touch bindings. Quest 3 with Virtual Desktop and VDXR is the tested v1.2.3 baseline. The preview bridge still needs a headset regression test. |
| Steam Frame | Native profile when available. Left View pauses, left D-pad Right handles card and nudge, and right A/B retain the primary and secondary actions. |
| PICO Neo3, 4, and 4 Ultra | Native profiles when the runtime exposes them, using the same physical layout as Quest where possible. |
| PS VR2 Sense on PC | Experimental SteamVR remapping through Khronos Generic or Oculus Touch. Intended face buttons are Cross for A, Circle for B, Square for X, and Triangle for Y. |

The Windows x64 preview targets The Coin Game 1.0.11 and MelonLoader 0.7.3. Steam Frame, PICO, and PS VR2 Sense need hardware feedback. Report the headset, controller, OpenXR runtime, and which hand and action failed. A relevant excerpt of `MelonLoader/Latest.log` can help. Remove personal paths before sharing it.

Preview asset: `TheCoinGameVR-MotionControls-v1.3.0-preview.1-Windows-x64.zip`

SHA-256: `343261155107CBA148D478C26220E182148F571D4738C5E0C3C2475F9DEB09BB`
